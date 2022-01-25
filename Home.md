# DataIngestionFmwk

## Definición

El programa lee los procesos a efectuarse desde un bucket definido en el archivo de configuración usando la conexión a base de datos definida en el archivo de conexiones y elegida dinámicamente, desde el archivo que describe el proceso.



En el archivo que se describe el proceso también se define el formato de archivo donde se guardan los resultados de las consultas, asi como tambien el bucket, el nombre y carpeta de el archivo de control, archivo que guarda datos de cada consulta, como cantidad de registros, nombre de tablas, columnas y tipos de datos de esas columnas.

## Requerimientos

Para el correcto funcionamiento de esta aplicación se debe tener instalado Java en la versión 1.8.




## Ejecución y prueba.

### Al momento de ejecutar la aplicación, tenemos una serie de parámetros(opcionales), para hacerlo.
* -t [false/true] Este parámetro indicará si la aplicación se ejecutará en modo test o no.
* -f [nombre del archivo]
* -d [nombre del directorio]


# CLASES Y METODOS

![Clases](https://github.com/JavierPerroux/document/blob/main/ClasesFmwk.jpg)

## DataBaseExecution
### DatabaseExecution()
### DatabaseExecution(Connection conn)
### DatabaseExecution(JSONObject jsonConfig, DBConnection dbConnection)

|Método|Descripción|
|---|---|
|disconnectoDatabase()| Cierra la conexión a la base de datos|
|boolean connectoDatabase() | Abre la conexión a la base de datos|
|checkConnection() | Comprueba la conexión|
| procesar() | Crea el archivo correspondiente al resultado del proceso realizado sobre las tablas implicadas, encripta los datos marcados como sensibles y aloja los archivos en el bucket indicado en el archivo de configuración. Devuelve true si el metodo funciono correctamente|

## CloudStorage
### CloudStorage(String serviceUserFile)
|Método|Descripción|
|---|---|
|boolean uploadFile(String filePath, String folder) | Sube el archivo correspondiente a filePath al bucket elegido en configFile|
|Page < Blob > downloadFiles() | Descarga los archivos almacenados en el bucket elegido en configFile|

## SanitizeQuery

### Esta clase sigue el patrón singleton

|Método|Descripción|
|---|---|
|String sanitize(String query) | Quita caracteres de salto de linea del formato \n y \r|
|String transformBlobToString(Blob row) | Transforma el tipo Blob a String|
|String transformClobToString(Clob row) | Transforma el tipo CBlob a String|
|String transformDateToString(Date date) | Transforma el tipo Date a String con el formato yyyy-MM-dd|
|String transformTimestampToString(Timestamp timestamp) | Transforma el tipo Timestamp a String con el formato yyyy-MM-dd HH:mm:ss|
|String encryptAndCompress(String value, String secretKey)  | Comprime y encripta datos de gran tamaño|
|String encrypt(String data, String key, String ivParameter, String algorithm, String mode) | Encripta datos con el algoritmo, modo y clave indicados, usando la clase Encrypt|
|String decrypt(String data, String key, String ivParameter, String algorithm, String mode) | Desencripta datos con el algoritmo, modo y clave indicados, usando la clase Encrypt|

## MaskData
### MaskData()
|Método|Descripción|
|---|---|
|String mask(String data) | Enmascara datos sensibles sustituyendo la mayoría de los caracteres por *|


## JsonUtils
### JsonUtils(String ctrlFileName)
|Método|Descripción|
|---|---|
|writeControlFile(String table, Set<String> cols, String date, Integer registerNumber) | Escribe el archivo de control correspondiente al proceso|

## EncryptCompress

|Método|Descripción|
|---|---|
|setKey(String myKey) | Define la clave de encriptacion a usar|
|encrypt(String strToEncrypt, String secret) | Encripta y comprime el texto ingresado como strToEncrypt usando la clave seteada, para el encriptamiento usa el algoritmo AES, mode ECB y padding PKCS5Padding|
|decrypt(String strToDecrypt, String secret) | Desencripta y descomprime el texto ingresado como strToDecrypt usando la clave seteada, para el desencriptamiento usa el algoritmo AES, mode ECB y padding PKCS5Padding|

## Encrypt
### El padding de encriptación siempre es PKCS5Padding
|Método|Descripción|
|---|---|
|static String encryptAESECB(String sSrc, String key) | Encripta el texto ingresado en el parámetro sSrc usando la clave de encriptación key, con el algoritmo AES y el modo ECB|
|static String decryptAESECB(String sSrc, String key) | Desencripta el texto ingresado en el parámetro sSrc usando la clave de encriptación key, con el algoritmo AES y el modo ECB|
|static String encryptAESCFB(String sSrc, String key) | Encripta el texto ingresado en el parámetro sSrc usando la clave de encriptación key, con el algoritmo AES y el modo CFB|
|static String decryptAESCFB(String sSrc, String key) | Desencripta el texto ingresado en el parámetro sSrc usando la clave de encriptación key, con el algoritmo AES y el modo CFB|
|static String encryptBlowfishECB(String sSrc, String key) | Encripta el texto ingresado en el parámetro sSrc usando la clave de encriptación key, con el algoritmo Blowfish y el modo ECB|
|static String decryptBlowfishECB(String sSrc, String key) | Desencripta el texto ingresado en el parámetro sSrc usando la clave de encriptación key, con el algoritmo Blowfish y el modo ECB|
|static String encryptBlowfishCFB(String sSrc, String key) | Encripta el texto ingresado en el parámetro sSrc usando la clave de encriptación key, con el algoritmo Blowfish y el modo CFB|
|static String decryptBlowfishCFB(String sSrc, String key) | Desencripta el texto ingresado en el parámetro sSrc usando la clave de encriptación key, con el algoritmo Blowfish y el modo CFB|
|static String encryptBlowfishOFB(String sSrc, String key) | Encripta el texto ingresado en el parámetro sSrc usando la clave de encriptación key, con el algoritmo Blowfish y el modo OFB|
|static String decryptBlowfishOFB(String sSrc, String key) | Desencripta el texto ingresado en el parámetro sSrc usando la clave de encriptación key, con el algoritmo Blowfish y el modo OFB|
|static String encryptTripleDESECB(String sSrc, String key) | Encripta el texto ingresado en el parámetro sSrc usando la clave de encriptación key, con el algoritmo TripleDES y el modo ECB|
|static String decryptTripleDESECB(String sSrc, String key) | Desencripta el texto ingresado en el parámetro sSrc usando la clave de encriptación key, con el algoritmo TripleDES y el modo ECB|
|static String encryptTripleDESCBC(String sSrc, String key) | Encripta el texto ingresado en el parámetro sSrc usando la clave de encriptación key, con el algoritmo TripleDES y el modo CBC|
|static String decryptTripleDESCBC(String sSrc, String key) | Desencripta el texto ingresado en el parámetro sSrc usando la clave de encriptación key, con el algoritmo TripleDES y el modo CBC|
