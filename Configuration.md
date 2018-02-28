# Configuration

## Annotations



## Builder

Using `EtherSpace.Builder` to construct a new instance.

```java
EtherSpace etherSpace = new EtherSpace.Builder()
        .provider("https://rinkeby.infura.io/") // Or your local node
        .credentials(new Credentials(YOUR_PRIVATE_KEY_OR_WALLET))
        .addCallAdapter(new CompletableFutureCallAdapter<>())
        .client(OkHttpClient.Builder().build())
        .build();
```

- **provider***:

  Ethereum node URL

- **credentials**: 

  Private Key or your wallet file. (format: [UTC JSON Keystore File](https://theethereum.wiki/w/index.php/Accounts,_Addresses,_Public_And_Private_Keys,_And_Tokens#UTC_JSON_Keystore_File))
  Can be `null` if you only want to make calls to constant functions.
  You Can also supply different credentials in [Options](#options).
    
- **calladapters**: 

  Etherspace supports different response types through `CallAdapter`. See [Sync / Async](#sync--async)

  Return Type | CallAdapter
  ----------- | -----------
  `kotlinx.coroutines.experimental.Deferred<T>` | `cc.etherspace.calladapter.CoroutineCallAdapter`
  `java.util.concurrent.CompletableFuture<T>` | `cc.etherspace.calladapter.CompletableFutureCallAdapter`
  `rx.Observable<T>` | `cc.etherspace.calladapter.RxCallAdapter`

- **client**:

  An `OkHttpClient`

## Sync / Async

All method calls in Smart Contract interface are synchronized by default.
Etherspace supports [Coroutine](https://kotlinlang.org/docs/reference/coroutines.html) (Kotlin), [CompletableFuture](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html) (Java), [RxJava](https://github.com/ReactiveX/RxJava) (Java) for asynchronized calls.
Just make sure the corresponding `CallAdapter` is added on EtherSpace builder.

### CoroutineCallAdapter

```kotlin
// Kotlin
interface CoroutineGreeter {
    @Throws(IOException::class)
    @Call
    fun greet(): Deferred<String>
}

val etherSpace = EtherSpace.build {
    provider = "https://rinkeby.infura.io/"
    callAdapters += CoroutineCallAdapter()
}
greeter = etherSpace.create(SMART_CONTRACT_ADDRESS, CoroutineGreeter::class.java)

runBlocking {
    println(greeter.greet().await()) // Should be Hello World
}
```

### CompletableFutureCallAdapter

```java
// Java
interface CompletableFutureCallAdapter {
    @Call
    CompletableFuture<String> greet() throws IOException;
}

EtherSpace etherSpace = new EtherSpace.Builder()
        .provider("https://rinkeby.infura.io/") // Or your local node
        .addCallAdapter(new CompletableFutureCallAdapter<>())
        .build();
Greeter greeter = etherSpace.create(SMART_CONTRACT_ADDRESS, CompletableFutureGreeter.class);

System.out.println(greeter.greet().join()); // Should be "Hello World"
```

### RxCallAdapter

```java
// Java
interface RxGreeter {
    @Call
    Observable<String> greet();
}

EtherSpace etherSpace = new EtherSpace.Builder()
        .provider("https://rinkeby.infura.io/") // Or your local node
        .addCallAdapter(new RxCallAdapter<>())
        .build();
Greeter greeter = etherSpace.create(SMART_CONTRACT_ADDRESS, RxGreeter.class);

greeter.greet().subscribe(System.out::println); // Should be "Hello World"
```

## Options

An `Options` can be appended to the parameter list in Smart Contract methods.
Properties in `Options` will override predefined settings in runtime.

```java
public interface Greeter {
    @Call
    String greet() throws IOException;
}

EtherSpace etherSpace = new EtherSpace.Builder()
        .provider("https://rinkeby.infura.io/") // Or your local node
        .build();
Greeter greeter = etherSpace.create(SMART_CONTRACT_ADDRESS, Greeter.class);

Options options = new Options(BigInteger.ZERO, BigInteger.valueOf(8_000_000), BigInteger.valueOf(22_000_000_000L), new Credentials(YOUR_PRIVATE_KEY_OR_WALLET));
TransactionReceipt receipt = greeter.greeter("Hello World", options);
```

## Gas

Adding a `@cc.etherspace.Gas` annotation to SmartContract interface or method to override the default gas settings.

```java
@Gas(gas = "8000000", gasPrice = "22000000000")
public interface Greeter {
    @Send
    @Gas(gas = "8000000", gasPrice = "22000000000")
    TransactionReceipt greeter(String greeting) throws IOException;
}
```
