# What is the Mevius?
 Mevius is the Library that can helps you to make your Socket Server more easier!

# Whats the benefit of OOP(Object-Oriented-Packet)?
 OOP will helps you to transfer your various data more efficiently
 Here is some example.
 ```java
 MeviusImagePacket packet = new MeviusImagePacket("path/to/img.jpg");
 client.getOutputStream().sendPacket(packet);
```
 And you can also encrypt your packet!
 ```java
 MeviusImagePacket packet = new MeviusImagePacket("path/to/img.jpg");
 MeviusCipherKey key = MeviusCipherKey.randomAES256Key();
 MeviusEncryptedPacket epacket = new MeviusEncryptedPacket(packet, key);
 client.getOutputStream().sendPacket(epacket);
 ```