# Adding an OS

You are always welcome to add new operating systems we might not have support for yet to Josi! To make that process a bit easier, we have created this little guide to help you through the process:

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
    MY_CUSTOM_OS(Family.OTHER);

}
```

For naming, please try to keep in line with the rest of the OSs that already exist (for example: use `WIN` instead of `WINDOWS`, spaces get replaced by `_`, ...).

## Add it to `OS.determine`

Open OS.java again and scroll down to a method called `determine`. If you've never taken a look behind the scenes of Josi, this method will probably be new to you. However, it's the heart of the library, as it is the place where the current OS actually gets determined.

Now you need to expand this method by adding a way to recognize your own OS. The way you will have to do this of course dependents, but if it's nothing too exotic it likely won't be any more difficult than modifying an existing `switch` statement. Just make sure not to break any of the existing code (run the tests!).

## Test it

Finally, move to [OSNameTests.java](https://github.com/cegredev/josi/blob/main/src/test/java/io/github/cegredev/josi/OSNameTests.java). Now you will need to incorporate your OS into our testing mechanism, by first choosing the array to add your OS to (based on its family) and then adding a string containing the OS enum name, its pretty name (i.e. the name that it will be visible as to Java) and optionally a version number. This really depends on the family you're adding to. Make sure to separate all of these values with a colon (`:`), or whatever the `SEPARATOR` variable might be at the time you're reading this.

For example: `"8_1:Windows 8.1"` or `"OS_BIG_SUR:Mac:10.16"`. Note that in these cases the prefixes `WIN` and `MAC` are automatically applied to the enum name by the test, so you can leave them out here.

## Push it!

If everything is in order, we'll be glad to accept your PR!