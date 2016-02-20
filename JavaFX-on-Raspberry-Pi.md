So apparently Oracle has removed support for JavaFX on ARM processors recently. I am trying to find a way to work around this. Will be using this page for notes.

The solution I found was to use an older version of Java 8. Uploaded it here:

[http://folk.ntnu.no/eivigri/jdk.tar.gz](http://folk.ntnu.no/eivigri/jdk.tar.gz)

To install it, unpack it using tar on the raspberry pi. Then move it to /opt/. Then you must add it to the PATH, which can be done in the /etc/profile file. Must also update JAVA_HOME to use this java.