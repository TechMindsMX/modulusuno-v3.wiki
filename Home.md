Welcome to the modulusuno-v3 wiki!

## Configuration Web

```groovy
dataSource {
  jndiName="java:comp/env/jdbc/modulusuno"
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

iva=16
speiFee=8.50
folio.serie='B'

finalTransfer='0 0 1 ? JAN-DEC TUE-SAT'
fixedCommission='0 0 2 ? JAN-DEC SUN-SAT'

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
  facturaCreate='factura/create'
  showFactura='emisor/#rfc/facturas/#file'
  showAccuse='emisor/#rfc/canceladas/#file'
  cancelFactura='factura/cancel'
  stpPayerAccount=""
  invoice='emisor'
  updateSerieForEmitter='emisor/updateSerie/#rfc'
}

stp {
  jks = "/home/ec2-user/.modulusuno/stp/prueba.jks"
  username = "prueba"
  password = "12345678"
  institutionOperation = "90646"
  typeAccount = "40"
  urls {
    payOrder = "http://demo.stpmex.com:7004/speidemo/webservices/SpeiServices"
  }
}

m1emitter {
  rfc='AAA010101AAA'
  businessName='TECHMINDS S.A. DE C.V.'
  stpClabe="646180132400000007"
  address {
    street='Calzada Las Águilas'
    streetNumber='2370'
    suite=''
    zipCode='01820'
    colony='Lomas de Axomiatla'
    neighboorhood=''
    country='México'
    city='Ciudad de México'
    town='Álvaro Obregón'
    federalEntity='Ciudad de México'
  }
}

quartz {
  autoStartup = true
  jdbcStore = false
}

```


Resource del context del tomcat

```xml
<Resource name="jdbc/modulusuno" auth="Container"
    factory="com.zaxxer.hikari.HikariJNDIFactory"
    type="javax.sql.DataSource"
    minimumIdle="5" 
    maximumPoolSize="10"
    connectionTimeout="300000"
    jdbcUrl="jdbc:mysql://localhost/base-datos"
    dataSourceClassName="com.mysql.jdbc.jdbc2.optional.MysqlDataSource"
    dataSource.serverName="localhost"
    dataSource.port="3306"
    dataSource.databaseName="base-datos"
    dataSource.user="user"
    dataSource.password="password" />
```

Agregar los siguientes jars al tomcat

```shell
wget http://central.maven.org/maven2/com/zaxxer/HikariCP/2.6.2/HikariCP-2.6.2.jar
wget http://central.maven.org/maven2/org/slf4j/slf4j-api/1.7.25/slf4j-api-1.7.25.jar
wget http://central.maven.org/maven2/mysql/mysql-connector-java/5.1.42/mysql-connector-java-5.1.42.jar
```
