# Skills de Tilopay para agentes de IA

Seis skills que usan el servidor MCP de Tilopay (`https://mcp.tilopay.com/mcp`, declarado en `.mcp.json`). Requieren una cuenta de Tilopay: al conectar, el servidor pide iniciar sesión con el usuario de Tilopay y un código de verificación (OAuth 2.1), y todas las herramientas actúan únicamente sobre la cuenta del usuario que inició sesión.

- cierre-de-caja — ventas del día/semana/mes, deducciones exactas, neto y próximo depósito
- cobrar-por-whatsapp — crea un cobro desde una frase y arma el mensaje de WhatsApp
- rechazos-y-recuperacion — rechazos por motivo, patrones y acciones para recuperar la venta
- conciliacion-mensual — ventas, reembolsos y liquidaciones cruzadas para el contador
- cfo-de-bolsillo — comparación de períodos, costo efectivo y proyección
- catalogo-y-cobros-fijos — productos, QR y feed del catálogo

## Instalación

- Claude Code / Cowork (plugin): `/plugin marketplace add tilopay/claude-plugins` y `/plugin install tilopay-mcp-skills@tilopay`.
- claude.ai (web/escritorio): Configuración → Capacidades → Skills → subir cada carpeta de `skills/` como .zip (una skill por .zip).

## Qué pueden hacer las herramientas del servidor MCP

La mayoría de las herramientas solo **consultan** datos del comercio: ventas, transacciones, liquidaciones, depósitos, reembolsos, suscripciones, catálogo, pedidos, contactos y tickets de soporte. Las siguientes van más allá: cambian algo en la cuenta del comercio o envían algo a un tercero. Claude pide confirmación al comercio antes de ejecutar cualquiera de ellas, y las que mueven dinero o borran datos exigen además un código de autorización enviado al canal registrado del comercio.

### Enviar y publicar
- Enviar enlaces de pago a un cliente por correo o WhatsApp (`tilopay_send_payment_link_email`, `tilopay_send_payment_link_whatsapp`, `tilopay_send_link_flow`).
- Enviar comprobantes de pago al cliente por correo (`tilopay_send_receipt`).
- Crear y enviar recordatorios de cobro a suscriptores con pagos fallidos o pendientes (`tilopay_create_reminder`, `tilopay_dunning_resolve`).
- Emitir y reenviar facturas electrónicas y notas de crédito ante Hacienda (Costa Rica) y al cliente (`facturacion_emitir`, `facturacion_nota_credito`, `facturacion_reenviar`).
- Publicar una tienda en línea pública (tilo.shop) y conectarle un dominio propio (`tilopay_store_create`, `tilopay_store_domain_connect`, `tilopay_store_social_links`).
- Abrir, comentar y cerrar tickets con el equipo de Soporte de Tilopay en nombre del comercio (`tilopay_support_ticket_create`, `tilopay_support_ticket_comment`, `tilopay_support_ticket_close`).

### Cobrar y mover dinero
- Crear un cobro con tarjeta guardada del cliente (`tilopay_create_charge`, `tilopay_charge_saved_card`, `tilopay_saved_cards_create_payments`).
- Tokenizar una tarjeta para cobrarla después (`tilopay_tokenize_card`).
- Modificar una transacción: capturar una preautorización, reversarla o reembolsarla (`tilopay_modify_transaction`).
- Liquidar, marcar como pagados o liquidar en lote pagos de suscripción (`tilopay_recurring_settle_link`, `tilopay_recurring_settle_batch`, `tilopay_recurring_mark_settled`).
- Crear, editar, pausar o cancelar planes, suscriptores y cupones, lo que cambia lo que se le cobra a un cliente (`tilopay_recurring_create_plan`, `tilopay_recurring_edit_plan`, `tilopay_recurring_manage_subscriber`, `tilopay_recurring_edit_subscriber`, `tilopay_recurring_edit_subscribers_batch`, `tilopay_recurring_create_coupon`).
- Extender la retención de un depósito de garantía (`tilopay_deposit_extend`).
- Aprobar o rechazar una transferencia bancaria pendiente desde la cuenta bancaria Tilopay del comercio (`banca_decide_approval`). Siempre requiere un código de un solo uso.

### Borrar
- Borrar enlaces de pago (`tilopay_delete_payment_link`), contactos (`tilopay_delete_contact`), productos del catálogo (`tilopay_catalog_delete_item`), planes y cupones de suscripción (`tilopay_recurring_delete_plan`, `tilopay_recurring_delete_coupon`), tarjetas guardadas de clientes (`tilopay_remove_saved_card`), URLs autorizadas (`tilopay_urls_delete`) y la tienda en línea del comercio (`tilopay_store_delete`).
- Los borrados son permanentes y nunca se ejecutan sin la confirmación del comercio en la conversación.

### Cambiar accesos y configuración
- Invitar o quitar empleados que pueden usar el asistente Tilopay del comercio (`tilopay_invite_employee`, `tilopay_remove_employee`, `tilopay_list_employees`).
- Listar usuarios del panel y cambiar entre los comercios a los que el usuario tiene acceso (`tilopay_panel_users`, `tilopay_switch_commerce`).
- Desvincular la cuenta Tilopay de Claude, revocando el acceso del servidor (`tilopay_unlink_account`).
- Cambiar la configuración de avisos, activar o desactivar la recepción de pedidos, actualizar la configuración de pedidos y tienda, y agregar o desactivar URLs autorizadas (`tilopay_set_notification_settings`, `tilopay_orders_setup`, `tilopay_orders_disable`, `tilopay_orders_settings`, `tilopay_store_orders_update`, `tilopay_urls_add`, `tilopay_urls_set_status`).
- Guardar o actualizar el perfil de negocio y los contactos del comercio (`tilopay_save_business_profile`, `tilopay_save_contact`).

### Lo que el servidor no hace
- Nunca lee ni guarda números de tarjeta en Claude; las tarjetas las tokeniza Tilopay.
- Nunca actúa sobre la cuenta de otro comercio; cada llamada queda limitada al usuario autenticado.
- No ejecuta acciones programadas por su cuenta desde este plugin; cualquier recordatorio o tarea con horario la crea el comercio explícitamente.

## What this server's tools can do (English)

The Tilopay MCP server (`https://mcp.tilopay.com/mcp`) connects Claude to the merchant's own Tilopay account. Authentication uses OAuth 2.1 with a Tilopay login and a two-factor code; every tool acts only on the account of the user who signed in.

Most tools **read** data (sales, transactions, settlements, deposits, refunds, subscriptions, catalog, orders, contacts, support tickets). The tools below change something in the merchant's account or send something to a third party. Claude asks the merchant to confirm before running any of them, and the ones that move money or delete data also require a one-time authorization code sent to the merchant's registered channel.

- **Send and publish:** send payment links by email or WhatsApp (`tilopay_send_payment_link_email`, `tilopay_send_payment_link_whatsapp`, `tilopay_send_link_flow`); send receipts (`tilopay_send_receipt`); create and send payment reminders (`tilopay_create_reminder`, `tilopay_dunning_resolve`); issue and resend electronic invoices and credit notes to Costa Rica's tax authority and the customer (`facturacion_emitir`, `facturacion_nota_credito`, `facturacion_reenviar`); publish a public online store and connect a custom domain (`tilopay_store_create`, `tilopay_store_domain_connect`, `tilopay_store_social_links`); open, comment on and close support tickets on the merchant's behalf (`tilopay_support_ticket_create`, `tilopay_support_ticket_comment`, `tilopay_support_ticket_close`).
- **Pay and charge money:** charge a customer's saved card (`tilopay_create_charge`, `tilopay_charge_saved_card`, `tilopay_saved_cards_create_payments`); tokenize a card (`tilopay_tokenize_card`); capture, void or refund a transaction (`tilopay_modify_transaction`); settle subscription payments (`tilopay_recurring_settle_link`, `tilopay_recurring_settle_batch`, `tilopay_recurring_mark_settled`); create, edit, pause or cancel plans, subscribers and coupons (`tilopay_recurring_create_plan`, `tilopay_recurring_edit_plan`, `tilopay_recurring_manage_subscriber`, `tilopay_recurring_edit_subscriber`, `tilopay_recurring_edit_subscribers_batch`, `tilopay_recurring_create_coupon`); extend a deposit hold (`tilopay_deposit_extend`); approve or reject a pending bank transfer from the merchant's Tilopay bank account (`banca_decide_approval`, always with a one-time code).
- **Delete:** payment links (`tilopay_delete_payment_link`), contacts (`tilopay_delete_contact`), catalog items (`tilopay_catalog_delete_item`), plans and coupons (`tilopay_recurring_delete_plan`, `tilopay_recurring_delete_coupon`), saved cards (`tilopay_remove_saved_card`), allowed URLs (`tilopay_urls_delete`) and the online store (`tilopay_store_delete`). Deletions are permanent and never run without the merchant's confirmation.
- **Change access and settings:** invite or remove employees (`tilopay_invite_employee`, `tilopay_remove_employee`, `tilopay_list_employees`); list panel users and switch commerces (`tilopay_panel_users`, `tilopay_switch_commerce`); unlink the Tilopay account from Claude (`tilopay_unlink_account`); change notification, order, store and allowed-URL settings (`tilopay_set_notification_settings`, `tilopay_orders_setup`, `tilopay_orders_disable`, `tilopay_orders_settings`, `tilopay_store_orders_update`, `tilopay_urls_add`, `tilopay_urls_set_status`); save the business profile and contacts (`tilopay_save_business_profile`, `tilopay_save_contact`).

The server never reads or stores card numbers in Claude, never acts on another merchant's account, and runs no scheduled actions on its own.

## Soporte

soporte@tilopay.com
