## Regenerar cuenta clabe de empresas

* Cambiar estatus de la empresa a VALIDATE
* Borrar registro de la empresa en modulus_uno_account
* En la bd de la api modulusuno, actualizar campo stpClabe de integra_user a cadena vacía
* Iniciar sesión con usuario con permisos para aprobar empresas y correr el flujo de aprobación
