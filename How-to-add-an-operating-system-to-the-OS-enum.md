# Adding an OS

You are always welcome to add new operating systems we might not have support for yet! To make that process a bit easier, we have created this little guide to help you through the process:

## Setup the development environment

(A Wiki entry on this is planned, but just cloning the project and opening it in IntelliJ should work)

## Add it to the enum

Open [OS.java](https://github.com/cegredev/josi/blob/main/src/main/java/io/github/cegredev/josi/OS.java) and add your OS to the list. Don't forget to add the right [family](https://javadoc.io/page/io.github.cegredev/josi/latest/io/github/cegredev/josi/OS.Family.html):

```java
public enum OS {

    // ...

    /**
     * If the OS is not very known, try to add some details here!
     */
    MY_CUSTOM_OS(OTHER);

}
```

For naming, please try to keep in line with the rest of the OSs that already exist (for example: use `WIN` instead of `WINDOWS`, spaces get replaced by `_`, ...).

## Add it to `OS.determine`

Open [OS.java](https://github.com/cegredev/josi/blob/main/src/main/java/io/github/cegredev/josi/OS.java) again and scroll down to a method called `determine`. If you've never taken a look behind the scenes of Josi, this method will probably be new to you. However, it's the heart of the library, as it is the place where the current OS actually gets determined.

Now you need to expand this method by adding a way to recognize your own OS. The way you will have to do this of course dependents, but for Windows and Mac systems it likely won't be any more difficult than modifying an existing `switch` statement. For Linux systems, you will likely need to know the contents of the `/etc/os-release` file of the distribution. Just make sure not to break any of the existing code (run the tests!).

## Test it

Finally, move to [OSNameTests.java](https://github.com/cegredev/josi/blob/main/src/test/java/io/github/cegredev/josi/OSNameTests.java). Now you will need to incorporate your OS into our testing mechanism, by first choosing which of the four arrays to add it to based on its family. Then, add a new instance of the appropriate `DetermineTest` to that array (i.e. `WDT`, `MDT`, ...) and give it the values it requires.

## Push it!

If everything is in order, we'll be glad to accept your PR!