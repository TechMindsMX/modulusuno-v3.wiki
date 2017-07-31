#URLs disponibles

ROLE_CORPORATIVE

/corporate/addCompany?id="${session.corporate.id}" -- Crear Nueva Empresa
/corporate/addUser?id="${session.corporate.id}" -- Alta Usuario
/corporate/users?id="${session.corporate.id}" -- Lista de Usuarios
/dashboard/index -- Todas las Empresas

Operador
  Operaciones
    Retiros 
      /cashOutOrder/create -- Nueva
      /cashOutOrder/list -- Listado
    Órdenes de Venta
      /saleOrder/create -- Nueva
      /saleOrder/list -- Listado
    Órdenes de Compra
      /purchaseOrder/create -- Nueva
      /purchaseOrder/list -- Listado
    Reembolsos a Empleados
      /purchaseOrder/createMoneyBackOrder -- Nueva
      /purchaseOrder/listMoneyBackOrders --Listado
    Recibo de Honorarios
      /feesReceipt/list -- Todas
      /feesReceipt/list?status=CREADA -- Creadas
    /movimientosBancarios -- Movimiento
    /movimientosBancarios/multiMovimientos -- Subir Movimientos Bancarios

Autorizador
  /dashboard/authorizations -- Autorizaciones