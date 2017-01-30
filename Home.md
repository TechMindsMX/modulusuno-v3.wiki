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
  url='http://localhost:8080'
  urlEmailer=http://localhost:8080'
  emailAdmin='email@email.com'
  recoveryToken='586d4755e1d4ae54524dd61d'
  recoveryRegistrationCode='586d4669e1d4ae54524dd61c'
  recoveryConfirm='586d45ebe1d4ae54524dd61b'
  newProvider='586d47ede1d4ae54524dd61f'
  newEmployee='586d4804e1d4ae54524dd620'
  newClient='586d47ade1d4ae54524dd61e'
  depositOrderAcceptStatus='586d4904e1d4ae54524dd621'
  depositOrderCancelStatus='586d4944e1d4ae54524dd622'
  saleOrderCancelStatus='586d4a38e1d4ae54524dd624'
  saleOrderAcceptStatus='586d49dde1d4ae54524dd623'
  cashOutOrderAcceptStatus='586d4ccde1d4ae54524dd627'
  cashOutOrderCancelStatus='586d4d1de1d4ae54524dd628'
  purchaseOrderAcceptStatus='586d4ad7e1d4ae54524dd625'
  purchaseOrderCancelStatus='586d4b24e1d4ae54524dd626'
  loanOrderAcceptStatus='586d4d9ae1d4ae54524dd629'
  loanOrderCancelStatus='586d4df5e1d4ae54524dd62a'
  feesReceiptAcceptStatus='586d4f5ce1d4ae54524dd62b'
  feesReceiptCancelStatus='586d4fb3e1d4ae54524dd62c'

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


Variables de Entorno necesarias

```shell
export SECRET_KEY_BASE=""
export AWS_ACCESS_KEY_ID=""
export AWS_SECRET_ACCESS_KEY=""
export AWS_BUCKET_NAME=""
export AWS_BUCKET_REGION=""
export NGINX_LOCAL="/Users/makingdevs/Documents/"
export DOMAIN_BASE_URL="-qa.modulusuno.com"

export VALUE_HOST_IP=34.197.222.71
export HOST_ZONE_ID=""
export DIRECTORY_TEMP_FILES="/Users/makingdevs/Downloads/"
```