#URLs disponibles

* Traspaso Final Manual
  * /managerApplication/executeFinalTransaction -- Ejecutar Proceso de Traspaso Final
  * /managerApplication/queryFinalTransactionResult -- Consultar Resultados de Traspaso Final

* Corporativo
  * /corporate/addCompany  "?id=${session.corporate.id}" -- Crear Nueva Empresa
  * /corporate/addUser  "?id=${session.corporate.id}" -- Alta Usuario
  * /corporate/users  "?id=${session.corporate.id}" -- Lista de Usuarios
  * /dashboard/index -- Todas las Empresas

* Administración
  * /company/show  "?id=${session.company}" -- Mi Empresa
  * /company/accountStatement -- Estado de Cuenta
  * /company/pendingAccounts --  Cuentas por Cobrar/Pagar
  * /company/pastDuePortfolio -- Cartera Vencida
* Registros
  * /businessEntity/create  "?clientProviderType=${com.modulus.uno.LeadType.CLIENTE}" -- Alta Cliente
  * /businessEntity/create  "?clientProviderType=${com.modulus.uno.LeadType.PROVEEDOR}" -- Alta Proveedor
  * /businessEntity/create  "?clientProviderType=${com.modulus.uno.LeadType.EMPLEADO}" -- Alta Empleado
  * /product/create -- Alta Producto/Servicio
  * /businessEntity/index -- Lista de Relaciones Comerciales
  * /product/index -- Mis Productos/Servicios
  * /businessEntity/massiveRegistration -- Alta Masiva de Relaciones Comerciales
  
  * /unitType -- Tipos de Unidad

* /dashboard/jobs -- Consultas

* Tesorero / Contador
  * /dashboard/jobs -- Ejecuciones
  * /payment/conciliation -- Conciliación de Cobros
  * /company/accountStatement -- Estado de Cuenta

* Operaciones
  * Retiros 
    * /cashOutOrder/create -- Nueva
    * /cashOutOrder/list -- Listado
  * Órdenes de Venta
    * /saleOrder/create -- Nueva
    * /saleOrder/list -- Listado
  * Órdenes de Compra
    * /purchaseOrder/create -- Nueva
    * /purchaseOrder/list -- Listado
  * Reembolsos a Empleados
    * /purchaseOrder/createMoneyBackOrder -- Nueva
    * /purchaseOrder/listMoneyBackOrders --Listado
  * Recibo de Honorarios
    * /feesReceipt/list -- Todas
    * /feesReceipt/list?status=CREADA -- Creadas
  * /movimientosBancarios -- Movimiento
  * /movimientosBancarios/multiMovimientos -- Subir Movimientos Bancarios
  * Nómina
    * /prePaysheet/create -- Crear Pre-Nómina
    * /prePaysheet/list -- Lista de Pre-Nóminas
    * /paysheet/list -- Lista de Nóminas

    * /paysheet/simulatorPaysheet

  * Contratos de Nómina
    * /paysheetContract/create -- Nuevo contrato
    * /paysheetContract/list -- Lista de Contratos

  * Contratos de Cotización
    * /quotationContract/create -- Nuevo Contrato de Cotización
    * /quotationContract -- Lista de Contratos de Cotización

  * Solicitudes de Cotización
    * /quotationRequest/create -- Solicitar Cotización
    * /quotationRequest -- Lista de Cotizaciones

  * Pagos de Cotizaciones
    * /quotationPaymentRequest/create -- Solicitar Pago de Cotización
    * /quotationPaymentRequest -- Lista de Pagos

  * Saldos de Cotizaciones
    * /quotationContract/chooseClientForBalance -- Consultar Saldo
 
  * Reportes de Cotizaciones
    * /quotationContract/generalBalance -- Balance General
    * /quotationContract/feeIncome  -- Comisiones

* Autorizador
  * /dashboard/authorizations -- Autorizaciones

* Empleado
  * /paysheetEmployee/choosePaysheetToShowReceiptsForCurrentUser -- Consultar Recibos de Nómina

* Grupos de Relaciones Comerciales
  * /businessEntitiesGroup/list -- Lista de Grupos
  * /businessEntitiesGroup/create -- Nuevo Grupo