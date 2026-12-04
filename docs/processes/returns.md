# Возвраты товара

> Техническая справка к странице [Возвраты товара](/overview/returns): таблицы, статусы, сервисы, эндпоинты, фоновые задачи, события и уведомления, деньги, сбои.
> Приоритет: **P0** (деньги заказа). Актуально на 2026-11-22.

Возврат ≠ спор. Спор — `POST /api/orders/{order}/dispute` → `OrderStatus::DISPUTED` + `OrderComplaint`, разбирается в `/admin/orders/disputes` ([Жизненный цикл заказа](/processes/order-lifecycle)). Возврат — отдельная сущность `OrderReturn` со своим жизненным циклом; статус заказа он меняет только при полном возврате денег (`REFUNDED`).

## Действующие лица

| Актор | Роль |
|---|---|
| **Покупатель** | `POST /api/orders/{order}/returns`, `escalate`, `cancel` |
| **Продавец** | `approve` / `reject` по браку и пересорту, `received` |
| **Поддержка** (`orders.view` / `orders.refund`) | Арбитраж, отметка получения за продавца, повтор возврата денег — `OrderReturnModerationController` |
| **Платформа** (`main`) | `ReturnEligibilityService`, `ReturnService`, `ReturnShipmentService`, `RefundPlanner` |
| **СДЭК** | Обратная заявка ПВЗ покупателя → пункт продавца, номер и накладная асинхронно; статусы посылки — опрос раз в час и вебхук `ORDER_STATUS` |
| **Касса агрегатора** | Возврат денег `RefundService::refundOrder()` с номенклатурой (чек возврата) |
| **Очередь** (VM-2) | `RefundOrderReturn`, `RefreshReturnShipmentTracking`, `CheckReturnShipmentStatus`, `SendOrderReturnNotifications` |

## Где что хранится

| Таблица / модель | Ключевые поля |
|---|---|
| `order_returns` (`App\Models\Order\OrderReturn`) | `order_id`, `buyer_id`, `seller_id` (денормализация), `reason_category` (`OrderReturnReason`), `status` (`OrderReturnStatus`), `buyer_comment`, `seller_comment`, `decision_reason`, `photos` (json, до 10 URL нашего хранилища), `requested_at`, `deadline_at` (зафиксирован при подаче), `decided_at`, `decided_by`, `resolution` (`full_refund` / `partial_refund` / `rejected`) |
| ↳ обратная посылка | `return_shipment_id`, `return_provider_uuid` (uuid заявки СДЭК), `return_tracking_number` (до присвоения = uuid), `return_label_url` (PDF), `return_tracking_notified_at` (письмо с номером ушло) |
| ↳ путь посылки (СДЭК) | `return_delivery_status` (последний `DeliveryStatus`), `return_tracking_data` (json: `events`, `last_location`, `last_checked_at`), `return_handed_over_at` (СДЭК принял), `return_arrived_at` (в пункте продавца), `return_delivered_at` (вручена продавцу). Метки ставятся один раз — по ним же письма не дублируются |
| ↳ деньги | `order_refund_id` → `order_refunds`, `refund_items_amount`, `refund_delivery_amount`, `return_shipping_cost`, `refund_total` |
| `order_return_items` (`OrderReturnItem`) | `order_item_id`, `quantity`, `unit_price_snapshot` (= `OrderItem::paidUnitPrice()`, с учётом промокода), `vat_code_snapshot`, `fiscal_name_snapshot`, `amount`, `item_reason` |
| `seller_ledger_entries` | `return_shipping_debit` (обратная доставка, ключ `return:{id}:shipping`), `agent_fee_rebill_debit` (комиссия агента, ключ `refund:{refund_id}:agent_fee`) |

Миграции: `2026_08_19_000900_create_order_returns_table`, `2026_08_19_001000_create_order_return_items_table`, `2026_11_22_100000_add_return_tracking_to_order_returns_table`, `2026_11_22_110000_add_return_delivery_status_to_order_returns_table`.

Одна активная заявка на заказ — инвариант приложения (`ReturnEligibilityService::check`), не БД: закрытых заявок может быть несколько.

## Правила допуска (`ReturnEligibilityService`)

| Основание (`OrderReturnReason`) | Срок, дн. | Конфиг | `requiresSellerDecision()` | `refundsDelivery()` |
|---|---|---|---|---|
| `proper_quality` | 7 | `payments.returns.proper_quality_days` (`PAYMENTS_RETURN_PROPER_QUALITY_DAYS`) | нет — автоодобрение | нет |
| `defective` | 14 | `payments.returns.defective_days` (`PAYMENTS_RETURN_DEFECTIVE_DAYS`) | да | да |
| `wrong_item` | 14 | то же | да | да |

- `deadlineFor()` = `delivered_at->startOfDay()->addDays(N - 1)->endOfDay()` — день вручения входит в срок. `delivered_at` ставится только по факту вручения (дата события перевозчика).
- Нет `delivered_at` → отказ «Заказ ещё не вручён — оформите отмену, а не возврат».
- **Б/У** — `isUsed()`: `product_snapshot['condition'] ?? product->condition` ≠ `Product::CONDITION_NEW`. Коллекционные — тоже Б/У (решение бизнеса, правится в одном месте).
- Отменённые до отправки позиции (`OrderItem::isCancelled()`) исключаются.
- `candidateOrders()` — заказы покупателя, вручённые не раньше максимального срока, без активной заявки, с хотя бы одной допустимой позицией и открытым сроком; потолок 50.

## Статусы (`OrderReturnStatus`)

| Код | Метка | Активна | Как попадает |
|---|---|---|---|
| `requested` | На рассмотрении | да | `ReturnService::request()` |
| `approved` | Одобрен | да | `approve()` — авто, продавец, поддержка |
| `awaiting_shipment` | Ожидает отправки | да | `ReturnShipmentService::create()` — заявка СДЭК создана |
| `in_transit` | В пути к продавцу | да | `applyReturnDelivery()` — по факту приёмки СДЭК (`DeliveryStatus::meansHandedToCarrier()`). Прибытие и вручение продавцу статус не меняют |
| `received` | Получен продавцом | да | `markReceived()` (продавец или поддержка); сюда же откат после отказа кассы |
| `refund_pending` | Возврат денег | да | `refund()` перед обращением к кассе |
| `refunded` | Деньги возвращены | нет | `refund()` после успеха |
| `rejected` | Отклонён | нет | `reject()` |
| `escalated` | Спор | да | `escalate()` — только отказ **продавца** (`canBeEscalatedByBuyer`: `decided_by == seller_id`) |
| `cancelled` | Отозван | нет | `cancel()` — только из `requested` / `escalated` |

`isActive()` = не `rejected/refunded/cancelled`; `scopeActive()` — то же в запросе. Решение (`approve`/`reject`) возможно только из `requested`/`escalated` (`assertPending`).

## Обзор

```mermaid
sequenceDiagram
  participant B as Покупатель
  participant API as OrderReturnController
  participant RS as ReturnService
  participant SH as ReturnShipmentService
  participant Q as Очередь
  participant S as Продавец
  B->>API: POST /orders/{order}/returns
  API->>RS: request() — eligibility, позиции, refreshPayoutWindow
  alt proper_quality
    RS->>RS: approve(null, «Автоодобрение…»)
  else defective / wrong_item
    RS-->>Q: OrderReturnUpdated(REQUESTED)
    S->>API: POST /orders/returns/{id}/approve
    API->>RS: approve(seller)
  end
  API->>RS: startReturnShipment()
  RS->>SH: create() — заявка СДЭК, AWAITING_SHIPMENT
  RS->>RS: markShipped(cost) — return_shipping_debit
  RS-->>Q: OrderReturnUpdated(APPROVED)
  Q->>Q: RefreshReturnShipmentTracking (15 мин) → TRACKING_ASSIGNED
  Q->>RS: CheckReturnShipmentStatus (час / вебхук) → applyReturnDelivery()
  RS-->>Q: IN_TRANSIT + RETURN_HANDED_OVER → RETURN_ARRIVED → RETURN_DELIVERED
  S->>API: POST /orders/returns/{id}/received
  API->>RS: markReceived() — RECEIVED
  RS-->>Q: OrderReturnUpdated(RECEIVED) + RefundOrderReturn
  Q->>RS: refund() — касса, REFUNDED, agent_fee_rebill_debit
  RS-->>Q: OrderReturnUpdated(REFUNDED)
```

## Сервисы

### `ReturnService` (`app/Services/Order/ReturnService.php`)

| Метод | Переход | Побочные эффекты |
|---|---|---|
| `request()` | → `requested` (→ `approved` для `proper_quality`) | Транзакция: заявка + позиции (снапшоты цены/НДС/названия), `deadline_at`, `Order::refreshPayoutWindow()`; событие `REQUESTED` только если нужно решение продавца |
| `approve()` | `requested/escalated` → `approved` | Только статус. Вызывающий **обязан** вызвать `startReturnShipment()` (HTTP к СДЭК вне транзакции подачи) |
| `startReturnShipment()` | `approved` → `awaiting_shipment` | Идемпотентен по `return_provider_uuid`; событие `APPROVED` один раз (по `return_tracking_notified_at`) |
| `refreshReturnTracking()` | — | Дотягивает номер/PDF; событие `TRACKING_ASSIGNED`, если номер появился и письмо ещё не уходило |
| `reject()` | `requested/escalated` → `rejected` | `refreshPayoutWindow()`, событие `REJECTED` |
| `escalate()` | `rejected` → `escalated` | Комментарий дописывается к `buyer_comment`; событие `ESCALATED` |
| `cancel()` | `requested/escalated` → `cancelled` | `refreshPayoutWindow()`, событие `CANCELLED`; из одобренной — «напишите в поддержку» |
| `markShipped()` | `approved` → `awaiting_shipment` (остальные не трогает) | `return_shipping_cost`, проводка `return_shipping_debit` продавцу, если стоимость > 0 |
| `applyReturnDelivery()` | `approved/awaiting_shipment` → `in_transit` | Статус СДЭК → метки и события: сдана/в пути — `return_handed_over_at`, `RETURN_HANDED_OVER`; в пункте продавца — `return_arrived_at`, `RETURN_ARRIVED`; вручена — `return_delivered_at`, `RETURN_DELIVERED` (без `received`!); `returned`/`cancelled` — только `return_delivery_status` и `Log::warning`. Назад не откатывает, `received` и дальше не трогает |
| `markReceived()` | `approved/awaiting_shipment/in_transit` → `received` | Идемпотентен для `received/refund_pending/refunded`; событие `RECEIVED`; `RefundOrderReturn::dispatch()->afterCommit()` |
| `refund()` | `received` → `refund_pending` → `refunded` | Блок, если по заказу есть `OrderRefund` в `pending`. `RefundPlanner::forReturn()` → `RefundService::refundOrder(..., updateOrderStatus: isFullReturn(), basket)`. Ошибка кассы → откат в `received` и исключение. Успех → суммы на заявке, `agent_fee_rebill_debit`, `refreshPayoutWindow()`, событие `REFUNDED` |

### `ReturnEligibilityService`

`check()`, `deadlineFor()`, `candidateOrders()`, `itemsBreakdown()` — см. [Правила допуска](#правила-допуска-returneligibilityservice).

### `ReturnShipmentService`

- `create()` — СДЭК `createDelivery`: `order_number` = `{номер}-R{id}` (иначе склеится с прямой посылкой), `shipment_point` = ПВЗ покупателя из `order.address`, `delivery_point` = пункт продавца, откуда уехал заказ (`DeliveryService::resolveSenderPointForOrder`, фолбэк `services.cdek.shipment_point`), только заявленные позиции и количество. Ошибка → `null`, заявка остаётся `approved`.
- `quote()` — тариф ПВЗ→ПВЗ в обратную сторону; сбой → `0.0`.
- `refreshTracking()` — `CdekProvider::refreshOrder(uuid)`: `cdek_number`, `qr_pdf_url`.
- `trackStatus()` — `CdekProvider::trackShipment(uuid)` (маппинг кодов общий с прямыми посылками); пишет `return_tracking_data`, время события переводит в пояс приложения.

Отдельная запись `order_shipments` под обратную посылку не создаётся: у заказа одна отправка (`Order::shipment` — hasOne), и поллинг статусов принял бы обратную посылку за прямую. Поэтому путь обратной посылки ведёт отдельная задача `CheckReturnShipmentStatus` по полям `order_returns.return_*`.

### `RefundPlanner::forReturn()`

- `itemsAmount` = Σ `order_return_items.amount` (фактически оплаченное, с учётом промокода).
- `deliveryAmount` = `order.delivery_cost` при `refundsDelivery()`, иначе 0.
- `buyerAmount` = товары + доставка.
- `agentFeeRebill` — комиссия агрегатора с суммы возврата, перевыставляется продавцу.
- `basket` — номенклатура чека возврата; `null` при полном возврате (агрегатор сам возвращает всё оплаченное).

## Выплата продавцу

Активная заявка замораживает выплату: `ReleaseDeliveredOrders` выбирает заказы `whereDoesntHave('returns', active)`. При подаче, эскалации, отказе, отзыве и возврате денег вызывается `Order::refreshPayoutWindow()`.

## Endpoints

### Покупатель и продавец (`auth:sanctum`)

| Метод | Путь | Метод контроллера | Кто |
|---|---|---|---|
| `GET` | `/api/profile/returns` | `OrderReturnController::buyerIndex` | покупатель, пагинация 20 |
| `GET` | `/api/profile/returns/candidates` | `candidates` | покупатель |
| `GET` | `/api/profile/seller/returns` | `sellerQueue` | продавец, `requested` → `escalated` → остальные, лимит 100 |
| `GET` | `/api/orders/{order}/returns/eligibility` | `eligibility` | покупатель: допустимость по основаниям + разбор позиций (`refund_unit_price`) |
| `GET` | `/api/orders/{order}/returns` | `index` | участник заказа |
| `POST` | `/api/orders/{order}/returns` | `store` (`StoreOrderReturnRequest`) | покупатель; 201, 422 при недопустимости |
| `POST` | `/api/orders/returns/{id}/approve` | `approve` | продавец |
| `POST` | `/api/orders/returns/{id}/reject` | `reject` (`reason` 5–2000) | продавец |
| `POST` | `/api/orders/returns/{id}/escalate` | `escalate` (`EscalateOrderReturnRequest`) | покупатель |
| `POST` | `/api/orders/returns/{id}/cancel` | `cancel` | покупатель |
| `POST` | `/api/orders/returns/{id}/received` | `received` | продавец |

`StoreOrderReturnRequest`: `reason_category` (enum), `comment` ≤ 2000, `photos` ≤ 10 (только URL нашего хранилища), `items[].order_item_id`, `items[].quantity`, `items[].reason`. Ответы — `OrderReturnResource`, кандидаты — `ReturnCandidateResource`.

### Админка (`OrderReturnModerationController`)

| Метод | Путь | Право | Что делает |
|---|---|---|---|
| `GET` | `/api/admin/orders/returns?status=` | `orders.view` | По умолчанию `escalated`; `all` или код статуса |
| `POST` | `/api/admin/orders/returns/{id}/approve` | `orders.refund` | `approve()` + `startReturnShipment()` |
| `POST` | `/api/admin/orders/returns/{id}/reject` | `orders.refund` | `reject()`, `reason` обязателен |
| `POST` | `/api/admin/orders/returns/{id}/received` | `orders.refund` | `markReceived()` за продавца |
| `POST` | `/api/admin/orders/returns/{id}/refund` | `orders.refund` | `refund()` **синхронно** — ответ кассы сразу в ответе |

Все POST пишутся в журнал действий (`admin.activity.logger`). Ответы — `AdminOrderReturnResource`; ошибки домена — 422 с текстом.

«Требует внимания» (`Admin\AttentionController`, право `orders.refund`):

| Ключ | Метка | Условие | Ссылка |
|---|---|---|---|
| `escalated_returns` | Возвраты в арбитраже | `status = escalated` | `/admin/orders/returns` |
| `returns_without_shipment` | Возвраты без обратной посылки | `approved`, `return_provider_uuid IS NULL`, решение > 30 мин | `?status=approved` |
| `returns_delivered_not_received` | Возврат вручён, получение не отмечено | `OrderReturn::deliveredNotReceived()`: активна, `return_delivered_at` > 48 ч | `?status=delivered_not_received` |
| `returns_parcel_problem` | Обратная посылка не дошла | `OrderReturn::parcelProblem()`: активна, `return_delivery_status` ∈ `returned`, `cancelled` | `?status=parcel_problem` |
| `stuck_return_refunds` | Возвраты денег не прошли | `received` > 30 мин | `?status=received` |

## Фоновые задачи

| Задача | Расписание | Что делает |
|---|---|---|
| `RefreshReturnShipmentTracking` | каждые 15 мин (`routes/console.php`), `withoutOverlapping`, unique 30 мин | Заявки `approved/awaiting_shipment/in_transit` с `return_provider_uuid`, решение ≤ 3 дней назад, без номера или PDF; лимит 200 → `refreshReturnTracking()` |
| `CheckReturnShipmentStatus` | ежечасно, `withoutOverlapping`; точечно — по вебхуку СДЭК (`CdekWebhookController` ищет uuid сначала в `order_shipments`, затем в `order_returns`) | `tries = 3`, unique по id/`all` на час. Заявки `approved/awaiting_shipment/in_transit` с `return_provider_uuid`, ещё не вручённые → `trackStatus()` → `applyReturnDelivery()` |
| `RefundOrderReturn` | по `markReceived()`, `afterCommit` | `tries = 1`, unique по `return:{id}` на час. Только из `received`. Сбой → `Log::critical`, заявка остаётся в `received` — повтор только кнопкой в админке |

Почему без автоповторов: при обрыве связи с кассой исход неизвестен, слепой повтор мог бы вернуть деньги дважды. Поэтому же `refund()` не идёт, если по заказу есть `OrderRefund` в `pending` — сначала сверка с выпиской.

## События и уведомления

`OrderReturnUpdated($return, $event)` — событие жизни заявки, а не смены статуса (одобрение проходит несколько статусов за запрос — письмо одно). Константы: `REQUESTED`, `APPROVED`, `TRACKING_ASSIGNED`, `RETURN_HANDED_OVER`, `RETURN_ARRIVED`, `RETURN_DELIVERED`, `REJECTED`, `ESCALATED`, `CANCELLED`, `RECEIVED`, `REFUNDED`.

`SendOrderReturnNotifications` (queued, `afterCommit = true`) выбирает адресатов и шлёт `OrderReturnNotification($return, $event, $role)`:

| Событие | Покупатель | Продавец |
|---|---|---|
| `REQUESTED` | ✅ «заявка принята» | ✅ «новая заявка» (событие бывает только при решении продавца) |
| `APPROVED` | ✅ «одобрен» + трек/PDF, если есть | ✅ «товар едет к вам» — только если решал **не** продавец (авто / поддержка) |
| `TRACKING_ASSIGNED` | ✅ номер + PDF | — |
| `RETURN_HANDED_OVER` | ✅ «СДЭК принял вашу посылку» | — |
| `RETURN_ARRIVED` | — | ✅ «ждёт вас в пункте СДЭК» |
| `RETURN_DELIVERED` | — | ✅ «вы получили возврат — отметьте получение» |
| `REJECTED` | ✅ причина; «можно оспорить» или «окончательно» | ✅ «спор решён в вашу пользу» — только если решала поддержка |
| `ESCALATED` | — | ✅ «покупатель оспорил» |
| `CANCELLED` | — | ✅ «покупатель отозвал» |
| `RECEIVED` | ✅ «продавец получил, 3–10 рабочих дней» | — |
| `REFUNDED` | ✅ сумма, в т.ч. доставка | — |

Каналы — `channelsFor($notifiable, 'orders', emailFallback: true)`: database/mail/Telegram/MAX по настройкам категории «Заказы», email как фолбэк. Шаблоны писем — `resources/views/emails/returns/`. Ссылки: покупателю `{frontend}/profile/returns`, продавцу `{frontend}/seller/returns`.

## Фронтенд

| Экран | Путь |
|---|---|
| Раздел «Возвраты» покупателя | `nuxt/pages/profile/returns/index.vue` |
| Карточка заявки в заказе | `nuxt/components/Orders/ReturnRequestCard.vue` (кнопки «Оспорить решение», «Отозвать заявку») |
| Кнопка «Вернуть товар» | `nuxt/pages/profile/orders/[id].vue` |
| Обратная посылка / фото | `nuxt/components/returns/Shipment.vue`, `Photos.vue` |
| Очередь продавца | `nuxt/pages/seller/returns/index.vue` |
| Админка | `/admin/orders/returns`, composable `useAdminReturns` |
| Публичная страница правил | `nuxt/pages/returns.vue` (`/returns`) |

## Что делать, если пошло не так

| Ситуация | Признак | Действие |
|---|---|---|
| СДЭК не принял обратную заявку | `approved`, `return_provider_uuid IS NULL`; «Возвраты без обратной посылки» | Оформить отправку вручную, сообщить покупателю номер |
| Номер так и не присвоен | `return_tracking_number = return_provider_uuid` > 3 дней | Задача уже не опрашивает — проверить заявку в кабинете СДЭК |
| Тариф обратной доставки = 0 | `return_shipping_cost = 0` у заявки в пути | Проставить сумму по накладной и провести списание продавцу вручную |
| Продавец не отмечает получение | `return_delivered_at` > 48 ч; «Возврат вручён, получение не отмечено» | Связаться с продавцом или админка → «Отметить получение» |
| Посылка не дошла до продавца | `return_delivery_status` = `returned`/`cancelled`; «Обратная посылка не дошла» | Выяснить в СДЭК: продавец не забрал (едет к покупателю) или заявку отменили. Решение — вручную: отметить получение и вернуть деньги или оформить посылку заново |
| Касса отказала | `received` > 30 мин; «Возвраты денег не прошли»; `Log::critical` | Сверить выписку → «Повторить возврат денег» |
| Висит незавершённый возврат | `refund()` → «По заказу висит незавершённый возврат денег» | Сверить `order_refunds.pending` с выпиской, закрыть запись, затем повтор |
| Покупатель просит отменить одобренный возврат | `cancel()` отказывает | Только вручную поддержкой: обратная заявка СДЭК и списание продавцу уже созданы |

## Как тестировать

Автотесты (`main/tests/Feature/Payment/`): `ReturnFlowTest.php` (правила, суммы), `ReturnApiTest.php` (эндпоинты), `ReturnArbitrationTest.php` (спор и решения поддержки), `ReturnLifecycleTest.php` (обратная посылка, трек, возврат денег, уведомления). Ручные сценарии — на странице [Возвраты товара](/overview/returns#сценарии-тестирования).

## Ключевые файлы

| Что | Где |
|---|---|
| Модели и enum'ы | `app/Models/Order/OrderReturn.php`, `OrderReturnItem.php`, `app/Enums/OrderReturnStatus.php`, `OrderReturnReason.php` |
| Сервисы | `app/Services/Order/ReturnService.php`, `ReturnEligibilityService.php`, `ReturnShipmentService.php`, `app/Services/Payment/RefundPlanner.php` |
| Контроллеры | `app/Http/Controllers/Api/Orders/OrderReturnController.php`, `app/Http/Controllers/Admin/OrderReturnModerationController.php` |
| Запросы и ресурсы | `app/Http/Requests/Order/StoreOrderReturnRequest.php`, `EscalateOrderReturnRequest.php`, `app/Http/Resources/OrderReturnResource.php`, `ReturnCandidateResource.php`, `Admin/AdminOrderReturnResource.php` |
| Задачи | `app/Jobs/RefundOrderReturn.php`, `RefreshReturnShipmentTracking.php`, `CheckReturnShipmentStatus.php`; вебхук — `app/Http/Controllers/Api/Webhook/CdekWebhookController.php` |
| События и уведомления | `app/Events/OrderReturnUpdated.php`, `app/Listeners/SendOrderReturnNotifications.php`, `app/Notifications/OrderReturnNotification.php`, `resources/views/emails/returns/` |
| Конфиг | `config/payments.php` → `returns` |
