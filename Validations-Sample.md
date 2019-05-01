# Movie-WS
## Validations Sample

### Null Element Validation Example 
- Request
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:mov="http://www.abstract.com/movies-ws">
   <soapenv:Header/>
   <soapenv:Body>
      <mov:addMovieRequest>
         <mov:title>Test</mov:title>
      </mov:addMovieRequest>
   </soapenv:Body>
</soapenv:Envelope>
```

- Response
```xml
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Header/>
   <SOAP-ENV:Body>
      <SOAP-ENV:Fault>
         <faultcode>SOAP-ENV:Client</faultcode>
         <faultstring xml:lang="en">Validation error</faultstring>
         <detail>
            <spring-ws:ValidationError xmlns:spring-ws="http://springframework.org/spring-ws">cvc-complex-type.2.4.b: O conteúdo do elemento 'mov:addMovieRequest' não está completo. Era esperado um dos '{"http://www.abstract.com/movies-ws":category}'.</spring-ws:ValidationError>
         </detail>
      </SOAP-ENV:Fault>
   </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```
###
- Request
```xml

```

- Response
```xml

```

