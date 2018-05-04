We are firm believers that cryptography should not be hard to use. As a matter of fact, we believe any tool/software/library/program should be simple and effortless. Lazysodium is a Java Libsodium library that makes it easy for developers to get started with solid and secure cryptography in Java.

Before we begin, please ensure you have added Lazysodium as a dependency in your project. This is outlined in the [readme](https://github.com/terl/lazysodium-java#get-started).

## Using Lazysodium

### 1. Initialise Sodium
The first step is to create a `sodium` object. The `sodium` object should only be initialised once as it loads the native libsodium library.

```java
// Place near the start of the program's execution.
Sodium sodium = new Sodium();

// Technically, you can start accessing sodium straight away.
// But the whole point of Lazysodium is to make libsodium
// easier to use, so keep reading below.
sodium.crypto_pwhash( /// );
```

The above code loads the *native* C libsodium library from Lazysodium's `resources` folder. This may not be ideal as you may not trust us to compile and build this C library correctly. Therefore, the `sodium` object also takes a path to a native libsodium library.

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
    path = "/usr/local/Cellar/libsodium/1.0.16/lib";
} else if (isLinux) {
    path = "/usr/local/lib/libsodium.so";
} else { 
  ...
}

Sodium sodium = new Sodium(path);
```

We shall leave you to find out how best to detect the platform as it may vary depending on your use-case.


### 2. Initialise Lazysodium
After initialising a `sodium` object you should now pass that `sodium` object to a `LazySodium` instance. 


## Using native libsodium
In one of the first steps above, you created a `sodium` object. You can actually use that object to call raw native C libsodium functions.

```java
Sodium sodium = new Sodium();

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