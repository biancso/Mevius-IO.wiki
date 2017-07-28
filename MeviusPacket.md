# MeviusPacket
 All Packets are based on MeviusPacket.
 
 - MeviusPacket
   - Basic material of MeviusPacketSystem
 - MeviusEncryptedPacket
   - Basic material of Encryption for MeviusPackets
 - [MeviusFilePacket](https://github.com/biancso/Mevius/wiki/MeviusPacket#meviusfilepacket)
   - The packet which can transfer files by byteArray
   - Recommend to send file under 10MB. It might takes much time
 - MeviusImagePacket
   - The packet which can transfer images by byteArray
 - MeviusObjectPacket
   - The packet which can transfer Serializable object by object
 - MeviusResponsablePacket 
   - Basic material of MeviusRequestPacket
   - Provide packet timeout
 - MeviusResponsePacket
   - The packet which give response for MeviusRequestPacket
 - [MevisTextPacket](https://github.com/biancso/Mevius/wiki/MeviusPacket#meviustextpacket)
   - The packet which can transfer text data

---------------------------------------


# Usage
 
> ## MeviusTextPacket
 How to create new MeviusTextPacket?
 ```java
 MeviusTextPacket packet = new MeviusTextPacket(YOUR_PACKET_DATA);
 ```
 how to receive data from packet?
 
 ```java
 packet.toString(); // Only works for MeviusTextPacket
 ```
> ## MeviusFilePacket
 How to create new MeviusFilePacket?
 ```java
 MeviusFilePacket packet = new MeviusFilePacket(new File("path/to/file"));
 ```
 how to receive file from packet?
 ```java
 packet.write(new File("path/to/file"));
 ```
 