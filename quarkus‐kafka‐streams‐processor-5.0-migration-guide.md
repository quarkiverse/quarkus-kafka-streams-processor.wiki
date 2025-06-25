## Kafka 4

This release is based on Quarkus 3.24 which entails a migration to Kafka 4.0. This has a few consequences on the code base of the extension, but also on its users.

Main impact is the deprecated Kafka 2.0 Processor interface has been dropped, and its support removed in `quarkus-kafka-streams-processor` 5.0.
So if the processor you defined is implementing `org.apache.kafka.streams.processor.Processor<K, V>`, you need to migrate it to `org.apache.kafka.streams.processor.api.Processor<K, V, K, V>`.

```diff
-import org.apache.kafka.streams.processor.AbstractProcessor;
+import org.apache.kafka.streams.processor.api.ContextualProcessor;
+import org.apache.kafka.streams.processor.api.Record;

 import io.quarkiverse.kafkastreamsprocessor.api.Processor;
 import lombok.extern.slf4j.Slf4j;

 @Processor
 @Slf4j
-public class PingProcessor extends AbstractProcessor<String, Ping> {
+public class PingProcessor extends ContextualProcessor<String, Ping, String, Ping> {

   @Override
-  public void process(String key, Ping ping) {
+  public void process(Record<String, Ping> ping) {
     // Count the number of characters in input message
-    int characterCount = ping.getMessage().length();
+    int characterCount = ping.value().getMessage().length();
     log.debug("Character count is {}", characterCount);
     Ping pong = Ping.newBuilder().setMessage(String.valueOf(characterCount)).build();
-    context().forward(key, pong);
+    context().forward(ping.withValue(pong));
   }
 }
```

If you are using state stores this could impact the tests you write on:

* the imports:

```diff
-import org.apache.kafka.streams.processor.MockProcessorContext;
+import org.apache.kafka.streams.processor.api.MockProcessorContext;
```

* the registering of state store in the `MockProcessorContext`:

```diff
   @BeforeEach
   void setUp() {
-    store.init(context, store);
-    context.register(store, null);
+    store.init(context.getStateStoreContext(), store);
+    context.getStateStoreContext().register(store, null);
   }
```
