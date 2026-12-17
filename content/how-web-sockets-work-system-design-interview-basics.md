---
schemaId: urn:gala:schema:content-frontmatter:2.0.0
schemaVersion: 2.0.0
id: 01a284f1-21f2-73f7-a537-23ef003d0484
kind: article
title: How Web Sockets work | System Design Interview Basics
description: WebSockets give you a two-way, real-time connection between browser and server. I compare them with polling and long polling, and explain when plain HTTP is the better choice.
language: en-US
authors:
- 01a284f1-e975-7522-9fca-7e3754e343ce
tags:
- websockets
- system-design
- networking
- http
- polling
status: published
createdAt: '2022-11-10T12:00:00.000Z'
publishedAt: '2022-11-10T12:00:00.000Z'
slug: how-web-sockets-work-system-design-interview-basics
hero:
  path: assets/content-how-web-sockets-work-system-design-interview-basics-hero.jpg
  alt: Thumbnail of the video "How Web Sockets work | System Design Interview Basics"
  role: informative
redirects: []
extensions: {}
---
*Adapted from the video [How Web Sockets work | System Design Interview Basics](https://www.youtube.com/watch?v=pnj3Jbho5Ck)*

> **TL;DR:** WebSocket is a protocol for bi-directional, real-time communication between a web server and a browser, sending and receiving data simultaneously over one TCP connection. Regular HTTP has the client ask and the server answer. Polling repeats that request over and over, creating many connections and empty responses. Long polling holds the request until data is available, but it still has to reconnect after timeouts. WebSockets keep one connection open after a handshake, which suits stock prices, chat and games, but they are overkill for data you fetch only once.

WebSocket is a protocol developed for bi-directional communication between a web server and a browser in real time. It is capable of sending and receiving data simultaneously over a TCP connection.

## How a standard HTTP request works

*[Watch from 0:12](https://www.youtube.com/watch?v=pnj3Jbho5Ck&t=12s)*

In a standard HTTP web request, the client opens the connection and requests data from the server. The server processes the request, builds the response, and finally sends the response back to the client.

## Polling

*[Watch from 0:25](https://www.youtube.com/watch?v=pnj3Jbho5Ck&t=25s)*

You might also have heard about polling, which I have described in one of my system design videos. It is a standard technique used by the vast majority of Ajax applications. The basic idea is that the client repeatedly requests data from the server. The client makes a request and waits for the server to respond, and if no data is available, an empty response is written.

Here is how the flow looks:

1. The client opens a connection and requests data from the server using regular HTTP.
2. The server calculates the response and sends it back, just like any regular HTTP traffic.
3. The client then sends requests to the server at regular intervals. It could be every one second, every 5 seconds, every 10 seconds, or even in milliseconds.

The problem with polling is that the client has to keep asking the server for new data. As a result, a lot of new connections are created and a lot of responses are empty, which creates a lot of HTTP overhead.

## HTTP long polling

*[Watch from 1:20](https://www.youtube.com/watch?v=pnj3Jbho5Ck&t=80s)*

A variation of traditional polling is HTTP long polling, which allows the server to push information to the client whenever data is available.

With long polling, the client requests information from the server exactly as in regular polling, but with the expectation that the server may not respond immediately. That is why this technique is sometimes referred to as hanging. If the server has no data available for the client, it does not send an empty response. It holds the request and waits until data becomes available, and then sends a complete response to the client.

Here is how the flow looks:

1. The client makes an initial request using regular HTTP and waits for a response.
2. The server delays its response until an update is available or a timeout has occurred.
3. When an update is available, the server sends a complete response to the client.
4. The client typically sends a new long poll request, either immediately upon receiving a response or after a pause to allow an acceptable latency period.

Each long poll request has a timeout, so the client has to reconnect periodically after the connection is closed due to timeouts. With HTTP, the client sends a request and once the response is received the connection is closed, which means every client request creates a new connection and has to wait for the full transaction between server and client.

Long polling does allow the server to push data to the client without the client making a request. But because of the timeouts and reconnects, it can be more resource intensive.

## What WebSockets give you

*[Watch from 3:14](https://www.youtube.com/watch?v=pnj3Jbho5Ck&t=194s)*

WebSockets, on the other hand, can keep a unique connection open while eliminating the latency problems that arise with long polling. A WebSocket is basically full duplex asynchronous messaging, so both the client and the server can stream messages to each other independently.

The protocol was crafted for implementation across browsers and servers, but it can also be used in messaging apps such as WhatsApp or Facebook Messenger.

A WebSocket typically works in three stages:

1. A client establishes a WebSocket connection using a WebSocket handshake.
2. If the server supports the protocol, it responds via the header to complete the handshake.
3. The WebSocket connection replaces the handshake on the same TCP connection, and at this point both parties can start sending data.

Typically, when the protocol is used, a WebSocket handler is connected by the user. The handler is a lightweight server machine that keeps an open connection with all the active users.

## Where WebSockets are used

*[Watch from 4:15](https://www.youtube.com/watch?v=pnj3Jbho5Ck&t=255s)*

WebSockets are heavily used in real-time web applications to show data at the client end that the backend server continuously sends.

- **Stock trading websites.** They display stock price fluctuations, with data continuously pushed by the backend server to the client.
- **Chat applications.** They establish a long connection only once for exchanging, publishing and broadcasting messages among individual users or groups of users, and they reuse the same connection for sending and receiving messages.
- **Gaming applications.** They also need the UI to refresh automatically without establishing a new connection.

## When not to use WebSockets

*[Watch from 4:56](https://www.youtube.com/watch?v=pnj3Jbho5Ck&t=296s)*

WebSockets are overkill if you want to fetch old data, or get data only once to process it. Data that is not required very frequently, or is fetched only once, can be queried with a simple HTTP request. In that scenario it is better not to use WebSocket and to go with the HTTP protocol.

*[Watch the full video on YouTube](https://www.youtube.com/watch?v=pnj3Jbho5Ck)*
