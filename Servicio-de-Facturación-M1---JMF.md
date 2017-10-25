## Panorama de la funcionalidad
Para los clientes de JMF, quienes requieren tener la posibilidad de disponer de ciertas cantidades de su cuenta empresarial y poder justificarlo fiscalmente, el Servicio de Facturación M1-JMF les permite solicitar las facturas correspondientes que sustenten la cantidad a disponer de su cuenta empresarial.

Para JMF, quien brinda el servicio de facturación a través de sus empresas definidas para tal fin, y que requiere tener control sobre las comisiones correspondientes a cada factura emitida, el Servicio de Facturación M1-JMF le permite emitir la factura correspondiente a una solicitud y registrar las comisiones asociadas a dicha factura, las cuáles fueron previamente establecidas para el cliente solicitante.

Además, este Servicio, permite realizar el pago proporcional a los comisionistas, mediante alguna de las opciones de pago disponibles (mediante factura, recibo de honorarios, pago de nómina*, efectivo/cheque). Dicho pago, puede realizarse por cada factura asociada, o bien, por las facturas asociadas en un período de tiempo especificado. Los comisionistas y sus porcentajes se definen previamente en el Servicio de Facturación M1-JMF.

## Crear Servicio de Facturación
Como usuario "autorizador de facturación" quiero registrar un servicio de facturación para un cliente en el que se indiquen los comisionistas y sus porcentajes, así como la comisión a cobrar por el servicio

## Solicitar una factura
Como usuario "cliente" quiero solicitar a JMF que me expida una factura por un monto para poder disponer de dicho monto menos las comisiones

## Procesar una solicitud de factura

Como usuario "operador de facturación" quiero visualizar las solicitudes de factura y generar la orden de venta correspondiente indicando la empresa a utilizar como emisora de la factura, para enviarla a autorización

## Registrar comisiones al timbrar una factura asociada a una solicitud de servicio de facturación

Como usuario "ejecutor", quiero que se registren las comisiones correspondientes a los comisionistas, cuando ejecute una orden de venta de un servicio de facturación para generar la factura asociada, para llevar el control de dichas comisiones y poder efectuar el pago correspondiente.

## Listar comisiones de un comisionista

Como usuario "operador de facturación" quiero listar las comisiones asociadas a un comisionista de servicios de facturación en un período determinado para poder generar el pago de dichas comisiones

## Generar pago de comisiones de un comisionista de tipo orden de compra/recibo de honorarios

Como usuario "operador de facturación" quiero generar el pago de comisiones de un período determinado generando una orden de compra/recibo de honorarios por el monto total de las comisiones del período, indicando la empresa a utilizar para generarla, para enviarla a autorización

## Conciliar comisiones de un comisionista vinculadas a una orden de compra/recibo de honorarios

Como usuario "tesorero", quiero que al pagar una orden de compra/recibo de honorarios asociada a un pago de comisiones, las comisiones vinculadas a dicha orden queden con estatus de pagada, para cerrar el pago de comisiones de un comisionista