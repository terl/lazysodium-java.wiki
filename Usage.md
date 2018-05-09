We are firm believers that cryptography should not be hard to use. As a matter of fact, we believe any tool/software/library/program should be simple and effortless. Lazysodium is a Java and Android Libsodium library that makes it easy for developers to get started with solid and secure cryptography.

Before we begin, please ensure you have added Lazysodium as a dependency in your project. This is outlined in the [readme](https://github.com/terl/lazysodium-java#get-started).

## Usage

### 1. Initialise Sodium
The first step is to create a `sodium` object. The `sodium` object should only be initialised once as it loads the native Libsodium library.

```java
// Place near the start of the program's execution.
// Use the following if in a Java program
Sodium sodium = Sodium.loadJava();

// Use the following if in a Android program
Sodium sodium = Sodium.loadAndroid();

// Technically, you can start accessing sodium straight away.
// But the whole point of Lazysodium is to make libsodium
// easier to use, so keep reading below.
sodium.crypto_pwhash( /// );
```

The above code loads the *native* C Libsodium library from Lazysodium's `resources` folder. This may not be ideal as you may not trust us to compile and build this C library correctly. Therefore, the `sodium` object also takes a path to a native Libsodium library.

```java
// This code is just to demonstrate using your own native C libsodium
// library. It's optional as we bundle the C libsodium library
// so you don't have to. 

String path;

if (isWindows) {
    path = "C:/libsodium/libsodium.dll";
} else if (isMacOs) {
    path = "/usr/local/lib/libsodium.dylib";
    // If using Homebrew
    path = "/usr/local/Cellar/libsodium/1.0.16/lib/libsodium.dylib";
} else if (isLinux) {
    path = "/usr/local/lib/libsodium.so";
} else { 
  ...
}

// For Java
Sodium sodium = Sodium.loadJava(path);

// For Android
Sodium sodium = Sodium.loadAndroid(path);
```

We shall leave you to find out how best to detect the platform as it may vary depending on your use-case.

Please note that if you're loading from the `resources` folder Java automagically prefixes "lib" to whatever library you're trying to load. Let's say you're trying to load `libsodium.so` which is in your `resources` folder, then you must write `sodium` and not `libsodium`. If you're providing a direct path, then you must include the "lib" prefix and extension. (Strange, huh?)


### 2. Initialise Lazysodium
After initialising a `sodium` object you should now pass that `sodium` object to a `LazySodium` instance. 

```java
// Optionally add a default charset.
LazySodium lazySodium = new LazySodium(sodium, StandardCharsets.UTF_8);
```

### 3. Native or Lazy
Now that you have a `lazySodium` object, you can start using Libsodium lazily or natively. The way we've developed Lazysodium is that you can cast the `lazySodium` object to the interfaces that you need at that time. It makes it much easier for you to code as modern text editors and IDEs can auto-suggest the code that you are interested in. Here's an example of said casting to accomplish password hashing.

```java
LazySodium lazySodium = new LazySodium(sodium);

// Now you can cast and use the enhanced native 
// Libsodium functions
PwHash.Native pwHash = (PwHash.Native) lazySodium;
boolean success = pwHash.cryptoPwHashStr(
    outputHash,
    PASSWORD_BYTES,
    PASSWORD_BYTES_LEN,
    PwHash.PWHASH_ARGON2ID_OPSLIMIT_MIN,
    PwHash.PWHASH_ARGON2ID_MEMLIMIT_MIN
);

// ... or you can use the lazy Libsodium functions.
// For example this is equivalent to the above.
PwHash.Lazy pwHashLazy = (PwHash.Lazy) lazySodium;
String hash = pwHashLazy.cryptoPwHashStr(
    PASSWORD_STR, 
    PwHash.PWHASH_ARGON2ID_OPSLIMIT_MIN,
    PwHash.PWHASH_ARGON2ID_MEMLIMIT_MIN
);
```

### 4. Afterword
All the various interfaces you can cast to are located in the [`interfaces`](https://github.com/terl/lazysodium-java/tree/master/src/main/java/com/goterl/lazycode/lazysodium/interfaces) package. All the constants are also located in those interface.

If you would like to contribute some code but you're not sure how, please view the [[contributor's guide|Contributor's-guide]].

## Using native Libsodium
In one of the first steps above, you created a `sodium` object. You can actually use that object to call raw native C Libsodium functions.

```java
Sodium sodium = Sodium.loadJava();

// Or android...
// Sodium sodium = Sodium.loadAndroid();

int res = sodium.crypto_pwhash(outputHash,
                outputHashLen,
                password,
                passwordLen,
                salt,
                opsLimit,
                memLimit,
                alg);

if (res == 0) { 
    // Successfully hashed a password!
}

```

To view all the functions, please view the [`Sodium`](https://github.com/terl/lazysodium-java/blob/master/src/main/java/com/goterl/lazycode/lazysodium/Sodium.java) class.


## Extra code samples
Please review the [test classes](https://github.com/terl/lazysodium-java/tree/master/src/test/java) for more code samples. They are pretty easy to follow.