Welcome to the modulusuno-v3 wiki!

## Configuration Web

```groovy
dataSource {
  pooled = true
  dbCreate = "none"
  driverClassName = "com.mysql.jdbc.Driver"
  username = "makingdevs"
  password = "makingdevs"
  url = "jdbc:mysql://localhost/modulusuno_web_development"
  properties {
    jmxEnabled = true
    initialSize = 5
    maxActive = 50
    minIdle = 5
    maxIdle = 25
    maxWait = 10000
    maxAge = 10 * 60000
    timeBetweenEvictionRunsMillis = 5000
    minEvictableIdleTimeMillis = 60000
    validationQuery = "SELECT 1"
    validationQueryTimeout = 3
    validationInterval = 15000
    testOnBorrow = true
    testWhileIdle = true
    testOnReturn = false
    jdbcInterceptors = "ConnectionState"
    defaultTransactionIsolation = java.sql.Connection.TRANSACTION_READ_COMMITTED
  }
}

grails.plugin.awssdk.accessKey = ""
grails.plugin.awssdk.secretKey = ""
grails.plugin.awssdk.bucketName = ""
grails.plugin.awssdk.protocol = "http://"
grails.plugin.awssdk.url.content = "s3.amazonaws.com/"
grails.server.url='http://localhost:8080'
grails.url.base.images='https://s3-qa.modulusuno.com/files'

emailer{
  url='https://emailer.modulusuno.com/timone/services/modulus/'
  newUser='newUser'
  register='register'
  forgot='forgot'
  notificationIntegrated='companyIntegrated'
  clientProvider='clientProvider'
  emailAdmin='sergio@makingdevs.com'
  depositOrder='depositOrder'
  authorizeSaleOrder='authorizeSaleOrder'
  notificationProcessorPayroll='processorPayrolls'
}

recovery.register="${grails.server.url}/confirmation?token="
recovery.forgot="${grails.server.url}/recovery/show?token="

first.access.register="${grails.server.url}/activation?token="

accepting.integrated="${grails.server.url}/company/show/"
rejected.integrated="${grails.server.url}/company/rejected/"
rejected.manager.integrated="${grails.server.url}/managerApplication/show/"
depositOrder.confirm.order ="${grails.server.url}/depositOrder/confirmDepositOrder/"
cashOutOrder.url="${grails.server.url}/cashOutOrder/show/"
iva=16
speiFee=8.50
folio.serie='B'

sepomex {
  url='https://sepomex.modulusuno.com/sepomex/'
}

modulus{
  url='http://stage.modulusuno.com/'
  facturacionUrl='http://facturacion-stage.modulusuno.com/facturacion/'
  username=''
  password=''
  clientId=''
  secret=''
  grant='password'
  token='oauth/token'
  users='services/integra/users'
  cashin='services/integra/tx/cashin'
  facturaCreate='factura/create'
  showFactura='emisor/#rfc/facturas/#file'
  cancelFactura='factura/cancel'
  cashout='services/integra/stp/cashout'
  receiptCreate='services/integra/tx/feesReceipt'
  loanCreate='services/integra/tx/transferFunds'
  integratorTransactions='services/integra/tx/integradora'
  integratorBalance='services/account'
  stpPayerAccount="6461801324"
  subAccountUser='services/integra/subAccountUser'
  invoice='emisor'
}

slack.token = ""
slack.channelName = ""
slack.active = true
```