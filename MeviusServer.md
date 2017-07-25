 # MeviusServer
 
  MeviusServer will helps you to control your server more easier

----------------------

#Usage
 > How to create Server?
  ```java
  
		try {
			MeviusServer server = new MeviusServer(SERVER_PORT);
			server.start();
		} catch (ServerCreateFailException e) {
			e.printStackTrace();
		}

```