# Software Used for this application
Below software are being used to run this application. 
* [jQuery](https://jquery.com)
* [SockJS 1.0.2](https://github.com/sockjs/sockjs-client)
* [STOMP 2.3.3](http://jmesnil.net/stomp-websocket/doc)
* [Spring-boot 1.5.3](https://spring.io/docs)
* [Apache Kafka 0.10.2](https://kafka.apache.org/0102/documentation.html)
* [Zookeeper 3.4.10](http://zookeeper.apache.org/doc/r3.4.10)
* [Maven 3.0](http://https://maven.apache.org)
<br />

# Architecture 
* The following image shows what happens when you make a request to a service.
![Architecture ](http://postfiles9.naver.net/MjAxNzA3MjZfMjg0/MDAxNTAxMDUxODMxMTU1.EDx49pwHRg6Urtd8wfLkX8RNJWzYBtFOBXHGbHYxVA4g.6rut2beS7ilE9UcUS2-gKO7UxIltehlua0xafNALhHwg.JPEG.jjiinn45/11.JPG?type=w3 "Architecture ")
<br />

# WebSocket Communication
![WebSocket Communication](http://postfiles14.naver.net/MjAxNzA3MjZfMTMg/MDAxNTAxMDUyMzM0MzUx.Px_KJtk3jidntEW2T_4qDlKhfX4LkA5UnYNYzH2LCMcg.ch3bP16zv9c7WGPVP674kBSJzPGKcB7iDh3YLfXxj50g.JPEG.jjiinn45/12.JPG?type=w3 "WebSocket Communication")
<br />

# Work Flow
* The Websocket(STOMP message) is used between the web browser and the server in this application.
* The server uses the kafka message queue.
1. When user A input a message through a web browser and transmits it as a STOMP message to the server.
2. When the server receives the STOMP message, it puts it in the kafka broker topic via the kafka producer.
3. kafka Consumer pulls a new message into the topic, and send it through websocket.
4. User B receive messages coming via websocket.
<br />

# WebSocket Protocol
WebSocket is a protocol which communicates between browser and web server. WebSocket works over TCP protocol. It opens a socket connection between browser and web server and start communication. WebSocket embeds sub protocol easily. In this application we are using STOMP over WebSocket.
<br />

# SockJS
SockJS is a java script library which provides websocket like object for browsers. SockJS provides cross browser compatibility and supports STOMP protocol to communicate with any message broker. SockJS works in the way that we need to provide URL to connect with message broker and then get the stomp client to communicate.
<br />

# STOMP Protocol
STOMP is Streaming Text Oriented Messaging Protocol. A STOMP client communicates to a message broker which supports STOMP protocol. STOMP uses different commands like connect, send, subscribe, disconnect etc to communicate.
<br />

# Message(STOMP)
* The service will accept messages containing a name in a STOMP message whose body is a JSON object. If the message given is "Hi~ Bread!!, How are u?", then the message might look something like this:

```json
{
    "user": "Seunghoon Oh",
    "message": "Hi~ Bread!!, How are u?"
}
```
<br />

# Java Configuration to Support Spring Boot WebSocket
This Application using one configuration class for WebSocket configuration.

**WebSocketConfig.java**
```java
package chatting;

import org.springframework.context.annotation.Configuration;
import org.springframework.messaging.simp.config.MessageBrokerRegistry;
import org.springframework.web.socket.config.annotation.AbstractWebSocketMessageBrokerConfigurer;
import org.springframework.web.socket.config.annotation.EnableWebSocketMessageBroker;
import org.springframework.web.socket.config.annotation.StompEndpointRegistry;

@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig extends AbstractWebSocketMessageBrokerConfigurer {

    @Override
    public void configureMessageBroker(MessageBrokerRegistry config) {
        config.enableSimpleBroker("/topic");
        config.setApplicationDestinationPrefixes("/app");
    }

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/chatting").setAllowedOrigins("*").withSockJS();
    }
}
```

## @EnableWebSocketMessageBroker Annottaion
EnableWebSocketMessageBroker has been introduced in Spring Boot. EnableWebSocketMessageBroker annotation enables a configuration class to support WebSocket. This annotation supports message broker.
<br />

## AbstractWebSocketMessageBrokerConfigurer
AbstractWebSocketMessageBrokerConfigurer has been introduced in Spring Boot. This class is extended by WebSocket Configuration class. We need to implement two methods of this class configureMessageBroker() and registerStompEndpoints().
<br />

## MessageBrokerRegistry
MessageBrokerRegistry has been introduced in Spring Boot. This class helps to register message broker. We can enable simple broker for topic conventionally. 
```java
 config.enableSimpleBroker("/topic");
 config.setApplicationDestinationPrefixes("/app");
```
In this application, we have enabled topic broker. And we need to define an application destination name using which browser and server will communicate over WebSocket. Here we have defined *app*
<br />

## StompEndpointRegistry
StompEndpointRegistry has been introduced in Spring Boot. StompEndpointRegistry register an end point for the STOMP over WebSocket. Check the below code snippet.
```java
  registry.addEndpoint("/chatting").setAllowedOrigins("*").withSockJS();
```
StompEndpointRegistry adds end point for STOMP communication. And enables SockJS. In this way STOMP client will send the message via the URL */app/chatting*
<br /><br />

# Controller class for WebSocket Comunication
In this Spring Boot controller class, there is two method. One is *sendMessage()* which used to send message from kafka producer to kafka coonsumer and another method is *sendFile()* which used to send file message.

**ChattingController.java**
```java
package chatting;

import chatting.kafka.producer.Sender;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.messaging.handler.annotation.MessageMapping;
import org.springframework.messaging.handler.annotation.SendTo;
import org.springframework.stereotype.Controller;

@Controller
public class ChattingController {

    @Autowired
    private Sender sender;
    private static String BOOT_TOPIC = "chatting";

    @MessageMapping("/message")
    public void sendMessage(ChattingMessage message) throws Exception {
        Thread.sleep(1000); // simulated delay
        sender.send(BOOT_TOPIC, message.getMessage() + "\\u0001" + message.getUser());
    }

    @MessageMapping("/file")
    @SendTo("/topic/chatting")
    public ChattingMessage sendFile(ChattingMessage message) throws Exception {
        System.out.println(message.toString());
      return new ChattingMessage(message.getFileName(), message.getRawData(), message.getUser());
    }
}
```

## @MessageMapping Annotation
@MessageMapping annotation has been introduced in Spring Boot. The method annotated with @MessageMapping works for WebSocket protocol communication. This defines the URL mapping.
<br />

## @SendTo Annotation
@SendTo has been introduced in Spring Boot. Once the request has reached to server over WebSocket, a calculation or any business logic is performed on the data and result is prepared. Now we need the URL pattern where the result will be sent and for this task @SendTo comes into picture. @SendTo defines a URL pattern to send result.
<br />

# Web Application Initializer Class
Find the web application initializer class.

**Application.java**
```java
package chatting;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

# Value Object to Communicate with JSON Data
Find the class to get JSON data from request. 

**ChattingMessage.java**
```java
package chatting;

public class ChattingMessage {

    private String message;
    private String user;

    public String getUser() {
        return user;
    }

    public void setMessage(String message) {
        this.message = message;
    }

    public void setUser(String user) {
        this.user = user;
    }

    public ChattingMessage(String message, String user) {
        this.user = user;
        this.message = message;
    }

    private String fileName;

    private String rawData;

    public String getFileName() {
        return fileName;
    }

    public void setFileName(String fileName) {
        this.fileName = fileName;
    }

    public String getRawData() {
        return rawData;
    }

    public void setRawData(String rawData) {
        this.rawData = rawData;
    }

    public ChattingMessage() {
    }

    public ChattingMessage(String fileName, String rawData, String user) {

        this.fileName = fileName;
        this.rawData = rawData;
        this.user = user;
    }

    public ChattingMessage(String message) {
        this.message = message;
    }

    public String getMessage() {
        return message;
    }

    @Override
    public String toString() {
        return "ChattingMessage{" +
                "message='" + message + '\'' +
                ", user='" + user + '\'' +
                ", fileName='" + fileName + '\'' +
                ", rawData=" + rawData +
                '}';
    }
}
```

# Kafka Producer
A producer class that sends messages to a specific topic.
```java
package chatting.kafka.producer;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Component;

@Component
public class Sender {
    private static final Logger LOGGER = LoggerFactory.getLogger(Sender.class);

    @Autowired
    private KafkaTemplate<String, String> kafkaTemplate;

    public void send(String topic, String data) {
        LOGGER.info("sending data='{}' to topic='{}'", data, topic);
        kafkaTemplate.send(topic, data);
    }
}
```

# Kafka Consumer
A consumer class that sends messages of a specific topic to websocket.
```java
package chatting.kafka.consumer;

import chatting.ChattingMessage;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.messaging.simp.SimpMessagingTemplate;
import org.springframework.stereotype.Service;

import java.util.Arrays;
import java.util.concurrent.CountDownLatch;

@Service
public class Receiver {
    private static final Logger LOGGER = LoggerFactory.getLogger(Receiver.class);

    @Autowired
    private SimpMessagingTemplate template;

    @KafkaListener(topics = "${topic.boot}")
    public void receive(ConsumerRecord<?, ?> consumerRecord) throws Exception {
        LOGGER.info("received data='{}'", consumerRecord.toString());
        String[] message = consumerRecord.value().toString().split("\\\\u0001");
        LOGGER.info("message='{}'", Arrays.toString(message));
        this.template.convertAndSend("/topic/chatting", new ChattingMessage(message[0], message[1]));
    }
}
```
# An Interactive UI using WebSocket Communication
UI is using two JS library sockjs.js and stomp.js.

**index.html**
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Chatting App</title>
    <link rel="stylesheet" href="css/normalize.min.css">
    <link rel='stylesheet prefetch' href='https://fonts.googleapis.com/css?family=Open+Sans'>
    <link rel='stylesheet prefetch' href='css/jquery.mCustomScrollbar.min.css'>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
<div class="chat">
    <div class="chat-title">
        <h1 id="full-name"></h1>
        <h2 id="nick-name"></h2>
        <figure class="avatar">
            <img id="user-img" src=""/></figure>
    </div>
    <div class="messages">
        <div class="messages-content"></div>
    </div>
    <div class="message-box">
        <textarea type="text" class="message-input" placeholder="Type message..."></textarea>
        <button type="submit" class="message-submit">Send</button>
        <button type="submit" class="message-file" onclick="getFile();">file</button>
    </div>
    <div style='height: 0px;width: 0px; overflow:hidden;'><input id="upfile" type="file" onchange="sub()"/></div>
</div>
<div class="bg"></div>
<script src='js/jquery.min.js'></script>
<script src='js/jquery.mCustomScrollbar.concat.min.js'></script>
<script src="js/index.js"></script>
<script src="/webjars/sockjs-client/sockjs.min.js"></script>
<script src="/webjars/stomp-websocket/stomp.min.js"></script>
</body>
</html>
```


**index.js**
```javascript

var user;
$(function(){
  // Temporary code for demo
  user = prompt("Please enter your name.", "steve");

  if(user != "steve" && user != "bread"){
   alert(user + " is an unauthorized user!!");
   window.close();
  }else if(user == null) {
    window.close();
  }else{
   alert(user + "!! Wellcome!!");
  }
});

var $messages = $('.messages-content'),
    d, h, m,
    i = 0;

$(window).load(function() {
  $messages.mCustomScrollbar();
});

$( window ).ready(function() {
  setInfo();  // Temporary code for demo
  connect();
});

var info = [
  'Brad Pitt|Bread|profile-80.jpg',
  'Seunghoon Oh|Steve|steve.jpg'
]

var userInfo;
var friendInfo;
var stompClient = null;

function setInfo() {
 if(user != "steve" && user != "bread"){
   alert(user + " is an unauthorized user!!");
   window.close();
   }

  if(user == "steve"){
    friendInfo = info[0].split('|');
    userInfo = info[1].split('|');
  }else{
    friendInfo = info[1].split('|');
    userInfo = info[0].split('|');
  }
  document.getElementById("full-name").innerHTML = friendInfo[0];
  document.getElementById("nick-name").innerHTML = friendInfo[1];
  document.getElementById('user-img').src="./img/"+friendInfo[2];
}

function updateScrollbar() {
  $messages.mCustomScrollbar("update").mCustomScrollbar('scrollTo', 'bottom', {
    scrollInertia: 10,
    timeout: 0
  });
}

function setDate(){
  d = new Date()
//  if (m != d.getMinutes()) {
    m = d.getMinutes();
    $('<div class="timestamp">' + d.getHours() + ':' + m + '</div>').appendTo($('.message:last'));
//  }
}

function insertMessage() {
  msg = $('.message-input').val();
  if ($.trim(msg) == '') {
    return false;
  }
  stompClient.send("/app/message", {}, JSON.stringify({ 'message': msg, 'user': userInfo[0] }));
  $('.message-input').val(null);
}

$('.message-submit').click(function() {
  insertMessage();
});

$(window).on('keydown', function(e) {
  if (e.which == 13) {
    insertMessage();
    return false;
  }
})

function getFile(){
   document.getElementById("upfile").click();
 }

function sub(){
  var file = document.getElementById('upfile').files[0];
  if(file.name != ""){
    var reader = new FileReader();
    var rawData = new ArrayBuffer();

    reader.loadend = function() {
    }
    reader.onload = function(e) {
        rawData = e.target.result;
        stompClient.send("/app/file", {},  JSON.stringify({'rawData': rawData, 'fileName': file.name, 'user': userInfo[0] }));
    }
    reader.readAsBinaryString(file);
  }
}
// Creating and connecting WebSocket
function connect() {
  var socket = new SockJS('/chatting');
  stompClient = Stomp.over(socket);
  stompClient.connect({}, function (frame) {
      stompClient.subscribe('/topic/chatting', function (contents) {
          var data = JSON.parse(contents.body);
          console.log(data);
          if(data.message != null){
            showMessage(data.user, data.message);
          } else {
            localStorage.setItem(data.fileName, data.rawData);
            showFileMessage(data.user, data.fileName, data.rawData);
          }
       });
  });
}

function saveFile(fileName) {
   var arrayBuffer =  localStorage.getItem(fileName);
    var a = document.createElement("a");
    document.body.appendChild(a);
    a.style = "display: none";
    var parts = [];
    parts.push(arrayBuffer);
    url = window.URL.createObjectURL(new Blob(parts));
    a.href = url;
    a.download = fileName;
    a.click();
    window.URL.revokeObjectURL(url);
}

function showMessage(user, message) {
  if(user == userInfo[0]){
    $('<div class="message message-personal">' + message + '</div>').appendTo($('.mCSB_container')).addClass('new');
    setDate();
    updateScrollbar();
  }else{
    var friendImgSrc = "img/"+friendInfo[2];
    $('<div class="message loading new"><figure class="avatar"><img src=\''+friendImgSrc+'\'/></figure><span></span></div>').appendTo($('.mCSB_container'));
    updateScrollbar();
    setTimeout(function() {
      $('.message.loading').remove();
      $('<div class="message new"><figure class="avatar"><img src=\''+friendImgSrc+'\' /></figure>' + message + '</div>').appendTo($('.mCSB_container')).addClass('new');
      setDate();
      updateScrollbar();
      i++;
      }, 1000 + (Math.random() * 20) * 100);
  }
}

function showFileMessage(user, fileName, rawData) {
  if(user == userInfo[0]){
    $('<div class="message message-personal">' + fileName + '&nbsp;&nbsp;<img src="img/download.png" height="15px" width="15px" onclick="return saveFile(\''+fileName+'\')"/></div>').appendTo($('.mCSB_container')).addClass('new');
    setDate();
    updateScrollbar();
  }else{
    var friendImgSrc = "img/"+friendInfo[2];
    $('<div class="message loading new"><figure class="avatar"><img src=\''+friendImgSrc+'\'/></figure><span></span></div>').appendTo($('.mCSB_container'));
    updateScrollbar();
    setTimeout(function() {
      $('.message.loading').remove();
      $('<div class="message new"><figure class="avatar"><img src=\''+friendImgSrc+'\' /></figure>' + fileName + '&nbsp;&nbsp;<img src="img/download.png" height="15px" width="15px" onclick="return saveFile(\''+fileName+'\')"/></div>').appendTo($('.mCSB_container')).addClass('new');
      setDate();
      updateScrollbar();
      i++;
      }, 1000 + (Math.random() * 20) * 100);
  }
}
```

# Additional Improvements
* Sign Up
* Login & Logout
* Binary file transfer function