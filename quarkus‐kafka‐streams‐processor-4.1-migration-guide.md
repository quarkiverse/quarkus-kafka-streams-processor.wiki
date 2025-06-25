## Transform ProducerOnSendInterceptor into OutputRecordInterceptor

`quarkus-kafka-streams-processor` 4.1 deprecates the [ProducerOnSendInterceptor interface](https://docs.quarkiverse.io/quarkus-kafka-streams-processor/dev/index.html#_producer_interceptor_deprecated). For reference, a bean of this type is like an HTTP response filter but for messages sent by the processor. Fortunately the new version introduces a new interface OutputRecordInterceptor that replace the ProducerOnSendInterceptor.

Example of migration:

```diff
 @ApplicationScoped
-public class HeaderHandlerProducerInterceptor implements ProducerOnSendInterceptor {
+public class HeaderHandlerOutputRecordInterceptor implements OutputRecordInterceptor {
   @Override
-  public ProducerRecord<byte[], byte[]> onSend(ProducerRecord<byte[], byte[]> producerRecord) {
+  public Record interceptOutputRecord(Record record) {
     record.headers().add("Header", "value".getBytes(StandardCharsets.UTF_8));
+    return record;
   }
 }
```