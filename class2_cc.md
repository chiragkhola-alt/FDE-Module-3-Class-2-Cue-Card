# Module 3 Class 2 Script: Hello FastAPI

---
title: Agenda of the Lecture
description: Class at a glance, tags, section summaries, and terminology overview
duration: 120
card_type: cue_card
---

### <span style="background-color: red;">Agenda ( for instructor only) </span>

### Class at a glance

| **Item** | **Details** |
| --- | --- |
| Module | Module 3 - The Platform's Backend: Orders, Payments & Real-Time Systems |
| Class | 2 of 21 - Hello FastAPI: Your First Working API |
| Technical title | FastAPI Fundamentals: Routing, Pydantic Models & Error Handling |
| Duration | 2 h 30 min, with one 8-minute break |
| Hands-on deliverable | CRUD endpoints for Meridian's orders in FastAPI, with Pydantic request and response models and an in-memory store |
| Meridian problem today | Bad orders getting into the system |
| Tested with | Python 3.13, FastAPI 0.165, Pydantic 2.14, uvicorn 0.56 (December 2026). FastAPI now needs Python 3.11 or newer |
| Before class | Python 3.11+ installed. A folder meridian-v2 with a virtual environment and `pip install "fastapi[standard]"` done. Postman or a terminal with curl. Keep the Class 1 endpoint table on a slide |

Code kit: every code snippet and terminal command in this script, in teaching order, each with a Copy button, plus the final main.py. Open the Class 2 code kit. Keep it open in a browser tab during class and paste from it instead of typing long blocks.

Animations in this script (open each in a browser tab before class): One request, two programs - The waiter who waits: WSGI vs ASGI - The route order trap - How Pydantic checks a request - Where does an exception go? - Memory is not storage. Animations with code also have a Copy code button under them.

### Tags used in this script

| **Tag** | **Meaning** |
| --- | --- |
| `[SAY]` | Say this point, in your own words |
| `[ASK]` | Ask the class. Wait for chat answers. Read two or three aloud |
| `[EXPECTED]` | Answers learners usually give. Build on them |
| `[TRAP]` | Learners usually answer this wrong. Let them commit first |
| `[REVEAL]` | The correct answer, after the trap |
| `[BOARD]` | Write or draw this. Leave it up |
| `[DEMO]` | Live coding. Type it, don't paste it. Learners code along |
| `[QUIZ]` | MCQ on screen. 45 seconds. Learners type A, B, C or D. Then discuss |
| `[CHECK]` | Quick pulse: thumbs up in chat if clear |
| `[PAUSE]` | Stop talking. Let them think |

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">Boxes like this are for you only. The rule for this class: learners must feel the pain of doing it by hand before FastAPI does it for them. Every feature comes as an answer to a problem they just hit. Every output in this script was produced by running the code; if your output differs slightly (timestamps, request IDs), that's expected.</span>

### Section summaries

| **Part** | **Time** | **What learners walk away with** |
| --- | --- | --- |
| 0 - Hook and agenda | 0:00-0:08 | Meridian's bad orders; why the backend must check every input |
| 1 - Why a framework? | 0:08-0:22 | A hand-written server with http.server and where it breaks; library vs framework; inversion of control; why FastAPI |
| 2 - Server vs app: WSGI, ASGI and uvicorn | 0:22-0:35 | Server program vs application; specifications; workers; WSGI vs ASGI with the waiter story; Starlette and Pydantic - Quiz 1 |
| 3 - Setup and first endpoint | 0:35-0:48 | Virtual environment, decorators, path operations, JSON, running with fastapi dev, localhost and ports |
| 4 - Path and query parameters | 0:48-1:08 | `{order_id}` in code, type hints that convert and check, filters, enums, the route order trap - Quiz 2 |
| Break | 1:08-1:16 | |
| 5 - Request bodies with Pydantic | 1:16-1:46 | From an if-else pile to a model: BaseModel, Field, regex, nested models, coercion, extra fields, validators - Quiz 3 |
| 6 - Response models and status codes | 1:46-1:58 | Stop leaking internal fields; separate input and output models; 201, 204; idempotency again - Quiz 4 |
| 7 - Errors done properly | 1:58-2:13 | HTTPException, our own exceptions, exception handlers, one error format everywhere, the Starlette 404/405 trap - Quiz 5 |
| 8 - Swagger and OpenAPI | 2:13-2:19 | The free, always up-to-date contract you can hand to a client |
| 9 - Full CRUD and the in-memory problem | 2:19-2:26 | All endpoints working; why memory is not storage |
| 10 - Wrap-up | 2:26-2:30 | Summary, terms defined today, homework, bridge to Class 3 |

Terms learners can already use (defined in Class 1): client, server, request/response cycle, frontend, backend, database, three-tier architecture, monolith, microservices, API (as a contract), REST, GraphQL, gRPC, SOAP, webhook, polling, HTTP, protocol, method, path, headers, body, status code families, Content-Type, rate limit, idempotent, resource, stateless, `{order_id}` placeholder, pagination, error format, request_id, happy path, curl, Postman, DevTools.

Terms this class defines before using them: http.server (HTTPServer, BaseHTTPRequestHandler), library, framework, inversion of control, server program vs application, specification, PEP, worker, WSGI, ASGI, Gunicorn, uWSGI, uvicorn, Starlette, Pydantic, virtual environment, decorator, path operation, localhost, port, hot reload, JSON (formally), type hint, path parameter, query parameter, enum, schema, validation, Pydantic model, nested model, parsing, serialization, regular expression, coercion (lax vs strict), validator, response model, exception, HTTPException, exception handler, 405, OpenAPI, YAML, Swagger UI, ReDoc, client library, CRUD, in-memory store. One-line introductions only (taught later): middleware (Class 4), dependency injection (Class 3), staging, WebSockets (Class 14).

Naming rule used throughout: every Meridian person is introduced with their role (for example, Divya Nair, Head of Channels), and spoken lines never say "Part N", because learners don't see part numbers.

---
title: Part 0 Hook the orders that should never have got in
description: Quick recap of Class 1 and Meridian's bad orders problem
duration: 480
card_type: cue_card
---

## <span style="color: skyblue;">Part 0 - Hook: the orders that should never have got in</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">0:00-0:08. Goal: a quick recap by asking questions, then one real Meridian problem that today's class will solve. Don't teach anything new here.</span>

### Quick recap, by asking

- `[SAY]` Hello everyone, good to see you all. Last class we didn't write even one line of code. Today we'll write a lot of code. But first, let's check what you remember from last class.
- <span style="background-color: red;color: White;">`[ASK]` "Rapid fire round. One word or one line in chat. Ready?"</span>
  - <span style="background-color: red;color: White;">"Who starts the conversation, the client or the server?"</span> `[EXPECTED]` Client.
  - <span style="background-color: red;color: White;">"Frontend shows things. Backend does what?"</span> `[EXPECTED]` Decides. <span style="background-color: red;color: White;">"And the database?"</span> `[EXPECTED]` Remembers.
  - <span style="background-color: red;color: White;">"An API is a...?"</span> `[EXPECTED]` Contract.
  - <span style="background-color: red;color: White;">"If I send the same POST twice, what do I get?"</span> `[EXPECTED]` Two orders. POST is not idempotent.
  - <span style="background-color: red;color: White;">"404 means? 422 means? And any 5xx means?"</span> `[EXPECTED]` Not found. Invalid data. The server's mistake.
- `[SAY]` Very good. Now, one rule from last class. Please write it down, because today's whole class is built on it.
- `[BOARD]` The backend never trusts the frontend. The backend is the last line of defence.

### The hook: a message from Farhan

- `[SAY]` So it's your second day at Meridian as the FDE. Farhan Khan, Meridian's Head of Customer Experience, sends you a message on Slack. He has copied some rows from the orders table. He says the warehouse team is totally confused by these orders.
- `[BOARD]` Show this:

```
ORDER_NO  CHANNEL     EMAIL            ITEM        QTY  PINCODE  TOTAL
104301    website     asha@            SNK-WHT-42    1  560001   4999
104302    flipkart    ravi@gmail.com   TEE-BLK-M     2  400050   1598
104303    cartwave    meena@yahoo.in   CAP-RED      -2  110001   -998
104304    website     kiran@gmail.com  SNK-WHT-42    1  56001    4999
104305    pressshop   dev@outlook.com  (none)        0  600028      0
```

- <span style="background-color: red;color: White;">`[ASK]` "You are the FDE here. Look at these five rows like a detective. What is wrong in each row? Type the order number and the problem in chat."</span>
- `[PAUSE]` Give 60 seconds. Read a few answers aloud.
- `[EXPECTED]`
  - 104301: The email has nothing after the @. So the order confirmation email will bounce.
  - 104302: Meridian doesn't even sell on Flipkart. So where did this order come from?
  - 104303: Quantity is minus 2, so the total is minus ₹998. What does a negative total even mean? Are we going to pay the customer for buying from us?
  - 104304: The pincode has only 5 digits. Indian pincodes have 6 digits. The courier can't deliver this.
  - 104305: No items and a total of ₹0. What will the warehouse pack?
- <span style="background-color: red;color: White;">`[ASK]` "Now the real FDE question. All five of these orders got saved in the database. Which part of the system should have stopped them? The frontend, the backend or the database?"</span>
  - `[EXPECTED]` Mixed answers. Many say frontend: "the website form should not allow this".
- <span style="background-color: red;color: White;">`[TRAP]` `[ASK]` "Okay, let's check that. Look at the channel column. Order 104303 came from Cartwave. Order 104305 came from PressShop. Did these two orders go through Meridian's website form?"</span>
  - `[EXPECTED]` No.
- `[REVEAL]` Correct. Remember from last class: Cartwave sends each new order to Meridian's Order Service by calling it directly. That's a webhook. And for PressShop, Meridian's own code keeps asking PressShop for new orders and then pushes them into the Order Service. In both cases there's no website form anywhere. And even the website form can be skipped. Remember the ₹1 sneakers request we sent straight from the terminal?
- `[SAY]` So see, the only place that sees every order, from every channel, is the backend. If the backend doesn't check the order, nobody checks it.
- `[SAY]` Meridian's old Order Service checks some of these things, but not all of them. And the engineers who wrote it have left the company. So today we start building v2, the new Order Service. And v2 will check every single field of every single order. And we'll do it without writing 200 if-statements.

### Agenda `[BOARD]`

- `[SAY]` Here's the plan for today. Six questions.

```
Today we answer six questions:
1. Why not just write a server by hand? What does a framework give us?
2. Who actually listens for requests on the network: our code, or some other program?
3. How do we turn last class's endpoint table into running code?
4. How do we stop bad data at the door, without 200 if-statements?
5. How do we control exactly what goes out, and with which status code?
6. How do we make every error look the same, so that callers can trust us?
```

- `[SAY]` By the end of today, last class's endpoint table will be running on your laptop. And all five of these bad orders will get rejected with a clear reason. Chalo, let's start.

---
title: Part 1 Why a framework Lets first do it by hand
description: Writing a hand-written server with http.server, library vs framework, inversion of control, and why FastAPI
duration: 840
card_type: cue_card
---

## <span style="color: skyblue;">Part 1 - Why a framework? Let's first do it by hand</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">0:08-0:22. Goal: learners write one endpoint with plain Python, see how much work it is and where it breaks, list the missing pieces themselves, and only then hear the word "framework". Run the naive server live on port 8001. Don't fix its bugs. The bugs are the lesson.</span>

### First, without any framework

- <span style="background-color: red;color: White;">`[ASK]` "Quick question before we touch FastAPI. Python can already talk HTTP. It has a built-in module for it. So why do we even need something called FastAPI? What do you think? Drop your thoughts in chat."</span>
  - `[EXPECTED]` "It's easier." "Less code." "Industry uses it." A few say "no need, plain Python is enough".
- `[SAY]` Okay, let's test the "plain Python is enough" team. We'll build just one endpoint from last class's table: GET /v1/orders/{order_id}, which returns one order. No framework. Only what comes with Python.

### What Python gives us: the http.server module

- `[SAY]` Python comes with a module called http.server. It has two ready-made classes that we'll use. Let me tell you what each one does, before we see the code.
- `[BOARD]`

```
http.server (comes with Python, nothing to install) gives two classes:
HTTPServer               -> opens a port on your computer and waits there.
                            When a request arrives, it accepts the connection
                            and passes the request to a "handler" class.
BaseHTTPRequestHandler   -> reads the raw HTTP text of the request (method, path, headers).
                            Then it calls a method named after the HTTP method:
                            GET request -> do_GET(),  POST request -> do_POST().
                            We write our own class that extends it, and we fill in do_GET().
```

- `[SAY]` So the division is simple. HTTPServer waits and accepts. BaseHTTPRequestHandler reads the request. And we write what to do with it. Keep this division in mind. It will come back in a few minutes.
- `[DEMO]` Show and run this file, naive_server.py. Walk through it line by line:

```python=
import json
from http.server import BaseHTTPRequestHandler, HTTPServer

ORDERS = {104223: {"order_id": 104223, "status": "placed", "total": 4999}}


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):                                   # called for every GET request
        parts = self.path.strip("/").split("/")         # "/v1/orders/104223" -> ["v1","orders","104223"]
        if len(parts) == 3 and parts[0] == "v1" and parts[1] == "orders":
            order = ORDERS.get(int(parts[2]))           # text "104223" -> number 104223
            body = json.dumps(order).encode()           # Python dict -> JSON text -> bytes
            self.send_response(200)                     # status line
            self.send_header("Content-Type", "application/json")
            self.end_headers()
            self.wfile.write(body)                      # send the body
        else:
            self.send_response(404)
            self.end_headers()


HTTPServer(("127.0.0.1", 8001), Handler).serve_forever()   # open port 8001, use Handler, wait forever
```

- `[SAY]` See how much we did by hand. We split the URL string ourselves. We checked each piece ourselves. We converted the text "104223" into a number ourselves. We converted the Python dict into JSON ourselves. We set the status code and the header ourselves.
- `[DEMO]` First, the normal case:

```
$ curl -i [http://127.0.0.1:8001/v1/orders/104223](http://127.0.0.1:8001/v1/orders/104223)
HTTP/1.0 200 OK
{"order_id": 104223, "status": "placed", "total": 4999}
```

- <span style="background-color: red;color: White;">`[ASK]` "Works. Now, before I run the next one, predict. There is no order 999. What status code should come back?"</span>
  - `[EXPECTED]` 404.
- `[DEMO]`

```
$ curl -i [http://127.0.0.1:8001/v1/orders/999](http://127.0.0.1:8001/v1/orders/999)
HTTP/1.0 200 OK
null
```

- <span style="background-color: red;color: White;">`[ASK]` "200 OK, and the body is just null. We saw this exact mistake last class. What was the problem with it?"</span>
  - `[EXPECTED]` "The status says OK, so the caller thinks it worked."
- <span style="background-color: red;color: White;">`[ASK]` "Now, /v1/orders/abc. Predict what happens."</span>
  - `[EXPECTED]` 404. Some say 400. Some say "it will crash".
- `[DEMO]`

```
$ curl -i [http://127.0.0.1:8001/v1/orders/abc](http://127.0.0.1:8001/v1/orders/abc)
curl: (52) Empty reply from server
```

- `[DEMO]` Now show the server's terminal. Among the error lines, point at this one:

```
ValueError: invalid literal for int() with base 10: 'abc'
```

- `[SAY]` See what happened. int("abc") failed inside our code. Our code crashed for this request, so no response was ever sent. curl got no status code, no message, nothing. Just an empty reply.
- <span style="background-color: red;color: White;">`[ASK]` "Who will call this endpoint in real life? Think of Meridian."</span>
  - `[EXPECTED]` The Meridian website, for the "track my order" page. The Module 4 dashboard.
- `[SAY]` Right. Now imagine the website developer has a small bug, and sends abc instead of the order number. What do they get back? Empty reply. No status, no message. They can't even tell if it's their bug, our bug, or the network. That's what bad error handling costs: other people's time.

### This was one endpoint. Meridian needs about 40.

- `[SAY]` Now see. This was just one endpoint. For this one endpoint we did a lot of work by hand, and we still got two bugs.
- <span style="background-color: red;color: White;">`[ASK]` "Meridian's v2 will need around 40 endpoints: orders, customers, products, webhooks and so on. If we write every one of them like this, what happens?"</span>
  - `[EXPECTED]` "We repeat the same work 40 times." "The same bugs can happen 40 times."
- `[SAY]` Exactly. So let's make a list. What all jobs did we do by hand for this one endpoint, or should have done? Type them in chat.
- `[BOARD]` Build the list from their answers. If something is missing, nudge them: "How will the website team know what to send us?"

```
Jobs every endpoint needs:
1. Routing         which function should handle GET /v1/orders/{order_id}?
2. Parsing         take 104223 out of the URL; read the JSON body of a POST
3. Validation      is it a number? is the quantity positive? is the pincode 6 digits?
4. Serialization   convert Python objects into JSON for the response
5. Status codes    201, 404, 422: the right one every time
6. Errors          a clear error message every time, never a crash or an empty reply
7. Documentation   so other developers know how to call us
```

- <span style="background-color: red;color: White;">`[ASK]` "Look at these seven. How many of them are about Meridian's business, like orders and payments?"</span>
  - `[EXPECTED]` Almost none. Maybe the validation rules.
- `[SAY]` Correct. These seven jobs are the same for every API in the world, whether it's Meridian, Swiggy or your bank. So writing them again and again by hand makes no sense. Someone already wrote them once, properly, and packaged them for everyone to use. That package is called a framework.

### Library vs framework

- <span style="background-color: red;color: White;">`[ASK]` "You've all used libraries, like json or requests. So is a framework just a bigger library? What's your guess?"</span>
  - `[EXPECTED]` Mostly "yes, a bigger library".
- `[SAY]` Not exactly. The real difference is about who calls whom. Let me explain with something you all know.
- `[SAY]` Think of Google Maps. When you need directions, you open Google Maps and ask it. Maps doesn't do anything until you call it. You are in control. That's a library: a tool your code calls whenever it wants.
- `[SAY]` Now think of an Uber driver. Does the driver go around searching for riders, deciding the fare and collecting payment? No. The Uber app does all that. The app finds a rider and sends the ride to the driver: "go to this pickup point". The driver only does the one part that is his job, which is driving. The app calls the driver. That's a framework.
- <span style="background-color: red;color: White;">`[ASK]` "So in FastAPI, who will be the Uber app, and who will be the driver?"</span>
  - `[EXPECTED]` FastAPI is the app. Our function is the driver.
- `[SAY]` Exactly. FastAPI receives the request, finds the right function, checks the data, and then calls our function. Our function only does Meridian's part: find the order, create the order. We never call our endpoint functions ourselves. FastAPI calls them.
- `[BOARD]` Formal definitions:

```
Library   = a collection of ready-made code that YOUR code calls when it needs it.
            You control the flow of the program.
            Example: json.dumps(...), requests.get(...)

Framework = ready-made code that controls the flow of the program,
            and calls YOUR code at the right moments.
            You fill in only the parts specific to your business.
            Example: FastAPI calls our get_order() when GET /v1/orders/104223 arrives.
```

| | **Library** | **Framework** |
| --- | --- | --- |
| Who is in control of the flow? | Your code | The framework |
| Who calls whom? | Your code calls the library | The framework calls your code |
| What do you write? | The whole program, using the library as a tool | Only the pieces the framework asks for |
| Everyday example | Google Maps: you open it when you need it | Uber app: it sends rides to the driver |
| Python example | json, requests | FastAPI, Django, Flask |

- `[SAY]` A framework basically says to you:
- `[BOARD]`

```
"Don't call us, we'll call you."
```

- `[SAY]` This idea has a proper name, which interviewers like to ask about: inversion of control. Normally your code is in control. With a framework, the control is flipped. The framework is in control and calls your code.

### Why FastAPI, out of so many frameworks?

- <span style="background-color: red;color: White;">`[ASK]` "Python has many web frameworks. Has anyone used Flask or Django? Type the one you've used."</span>
- `[SAY]` All three are popular and used in real companies. Here is a short, honest comparison:

| **Framework** | **Known for** | **Where you'll meet it** |
| --- | --- | --- |
| Django | Comes with everything built in: admin panel, database tools, login | Big, older web applications that show web pages and have an admin panel |
| Flask | Very small and flexible. You add the pieces you need yourself | Small internal services that companies wrote a few years ago |
| FastAPI | Made specially for APIs. It reads Python type hints (labels like order_id: int that say what type a value should be; we'll see them properly in a few minutes) and uses them to check data and write documentation automatically. It also handles many waiting requests at the same time very well | New API services, services that talk to many outside systems, and apps built around LLMs |

- `[SAY]` Two more reasons why FastAPI matters for you as an FDE.
- `[SAY]` One: if you look at FDE job descriptions, FastAPI comes up again and again. Companies expect FDEs to build and fix Python APIs quickly at client sites.
- `[SAY]` Two: FastAPI has become the usual choice for AI applications in Python, meaning apps that call LLMs like GPT or Claude. Why? An LLM call can take several seconds, and FastAPI is good at handling many such waiting requests together. And the same tool FastAPI uses for checking data, called Pydantic, is used to check the JSON that LLMs send back. You'll meet Pydantic properly today.
- `[SAY]` Now, why FastAPI for Meridian? Meridian's v2 is not a website with pages. It is only an API: Cartwave, the Meridian website and the Module 4 dashboard send it requests, and it sends back JSON. FastAPI is built exactly for this kind of work.
- `[SAY]` And one practical point. At many client companies you'll find old code written in Flask or Django. Don't worry. Routing, validation and error handling, everything we learn today works the same way in those frameworks. Only the syntax is different.
- `[CHECK]` "Thumbs up if 'the framework calls your code' is clear."

---
title: Part 2 Server vs app WSGI ASGI and uvicorn
description: Separating the server program from the application, WSGI vs ASGI, Starlette, and Pydantic
duration: 780
card_type: cue_card
---

## <span style="color: skyblue;">Part 2 - Server vs app: WSGI, ASGI and uvicorn</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">0:22-0:35. Goal: learners understand that two different programs work together (a server program and our application), why they need an agreed specification between them (WSGI, ASGI), and where uvicorn, FastAPI, Starlette and Pydantic sit. Keep async/await and the event loop for Class 4. Only the idea today: "don't stand and wait". Keep the naive server code on screen at the start.</span>

### Two very different jobs, even in our naive server

- `[SAY]` Look at our naive server code once more. Especially the last line.

```python=
HTTPServer(("127.0.0.1", 8001), Handler).serve_forever()
```

- <span style="background-color: red;color: White;">`[ASK]` "In our whole file, where did we write the code to open port 8001, wait for requests and read the raw HTTP text coming over the network?"</span>
  - `[EXPECTED]` "We didn't. HTTPServer and BaseHTTPRequestHandler did it."
- `[SAY]` Correct. That one line hides a lot of work: open port 8001, wait, accept every new connection, read the bytes, understand the HTTP. Then our do_GET only had to decide what to send back for an order. So even in our small file, there were two very different jobs:

```
Job 1: receive and reply                    Job 2: decide the answer
(done by HTTPServer + BaseHTTPRequestHandler) (done by our do_GET)
- open a port and wait for connections       - look at what the caller asked for
- read the raw bytes coming from the network - apply Meridian's rules
- understand HTTP: method, path, headers     - decide the response
- send the response bytes back
Same for every app in the world.             Different for every business.
```

- <span style="background-color: red;color: White;">`[ASK]` "Think of a restaurant. Does the chef stand at the entrance, welcome guests, take their orders and serve the plates?"</span>
  - `[EXPECTED]` No. Waiters and the reception do that. The chef stays in the kitchen and cooks.
- `[SAY]` Same thing here. In real systems, these two jobs are done by two separate programs.
- `[BOARD]`

```
Server program (web server)  = the program that listens on a port, accepts connections,
                               reads HTTP requests and sends HTTP responses.
                               Restaurant: the waiters and the reception.

Application (app)            = our code that decides what the response should be.
                               Restaurant: the kitchen.
```

- `[SAY]` Now, very important. FastAPI helps us write the application part, the kitchen. FastAPI is not a server program by itself. So whenever we run a FastAPI app, we run it inside a server program. The server program we'll use today is called uvicorn. And later today, when we type the command fastapi dev, that command starts uvicorn for us automatically. So you will never feel it, but uvicorn is always there.
- <span style="background-color: red;color: White;">`[ASK]` "Why keep them separate? Why not let FastAPI also do the server work?"</span>
  - `[EXPECTED]` "So each can be good at its own job." "So we can change one without the other."
- `[SAY]` Both correct. Writing a good server program is hard: thousands of connections, slow networks, security. And it's the same work for every app. So a few experts write server programs once, very well, and all of us just write our apps. And if a better server program comes tomorrow, we can switch to it without changing our app.

### The agreement between the server and the app

- <span style="background-color: red;color: White;">`[ASK]` "But wait. The server program is written by one team, our app by another. When a request comes, how does the server know how to hand it over to our app? And how does our app hand the answer back?"</span>
  - `[EXPECTED]` "They need some common format." "Some rules both follow."
- `[SAY]` Right. Think of the electric socket in your wall and the plug of your phone charger. The socket is the server program. It's fixed in the wall, it supplies the power. The plug is our app. Any Indian plug, from any brand, fits any Indian socket. Why? Because both are made following one agreed standard: the shape of the pins, the distance between them, the voltage. Nobody makes a "Samsung-only" socket.
- `[SAY]` Python has exactly this kind of agreement between server programs and apps. A written document of agreed rules like this has a formal name.
- `[BOARD]`

```
Specification (spec) = a written document of agreed rules that two independent pieces
                       of software both follow, so that they work together.

In Python, official specifications are published as PEPs
(Python Enhancement Proposals): numbered documents that describe a Python standard.

The server <-> app specification in Python = WSGI (older) or ASGI (newer).
            Socket = server program. Plug = our app. WSGI/ASGI = the standard pin shape.
```

### Before WSGI: one more word, "worker"

- `[SAY]` One small term first, because we need it in a second. A server program usually runs several copies of our app at the same time, so that it can handle several requests in parallel. Like a restaurant with several waiters.
- `[BOARD]`

```
Worker = one running copy of the app inside the server program.
         4 workers = 4 copies of our app, handling requests side by side.
```

### The older specification: WSGI

- `[BOARD]`

```
WSGI = Web Server Gateway Interface
     = the specification for connecting Python server programs and Python apps
       (first published in 2003 as PEP 333, updated as PEP 3333)
     = one request comes in -> the app runs -> one complete response goes out
     = while a worker is handling one request, that worker can't do anything else

Frameworks built on it: Flask, Django (classic)
Server programs for it: Gunicorn and uWSGI (both are popular WSGI server programs,
                        the way uvicorn is for ASGI)
```

- <span style="background-color: red;color: White;">`[ASK]` "Now think of Meridian. Our app calls ShipFast, the courier company, to create a shipment. ShipFast takes 8 seconds to reply. What is that worker doing for those 8 seconds?"</span>
  - `[EXPECTED]` Just waiting. Doing nothing.
- <span style="background-color: red;color: White;">`[ASK]` "And if a new customer's request comes in during those 8 seconds?"</span>
  - `[EXPECTED]` It has to wait for a free worker.
- `[DEMO]` Optional, 2 minutes. Our naive HTTPServer also handles one request at a time. Add a slow path to a copy of the naive server:

```python=
import time


class H(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/slow":
            time.sleep(5)           # pretend we are waiting for ShipFast
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"done\n")
```

- `[DEMO]` In one terminal call /slow. Immediately, in a second terminal, call /fast. The fast request also takes about 5 seconds (it took 4.7 s when we tested), because it waited behind the slow one.
- <span style="background-color: red;color: White;">`[ASK]` "Let's take this to the restaurant. A waiter takes your order to the kitchen. Then he stands at the kitchen door until your food is ready. 20 minutes. How many other tables can he serve in that time?"</span>
  - `[EXPECTED]` None. Everyone else waits.
- <span style="background-color: red;color: White;">`[ASK]` "What would a smart waiter do?"</span>
  - `[EXPECTED]` Give the order slip to the kitchen, go and serve other tables, and come back when the food is ready.
- `[SAY]` Now remember Vikram Shetty, Meridian's CTO, from last class. On sale day, checkout froze. And the servers were not busy. They were waiting for ShipFast. That's exactly the waiter standing at the kitchen door.

### The newer specification: ASGI

- `[BOARD]`

```
ASGI = Asynchronous Server Gateway Interface
     = the newer specification for connecting Python server programs and Python apps
       (written and maintained by the Django project team; it's not a PEP)
     = the app is allowed to PAUSE while it waits (for ShipFast, for the database),
       and the server program uses that time to work on other requests
     = also supports connections that stay open for a long time, like WebSockets
       (a connection that stays open so the server can keep pushing live updates; Class 14)

Frameworks built on it: FastAPI, Starlette, newer versions of Django
Server programs for it: uvicorn (the one we use)
```

- `[SAY]` "Asynchronous" simply means: start a task, don't stand and wait for it, come back when it's done. The smart waiter.
- <span style="background-color: red;color: White;">`[TRAP]` `[ASK]` "So if we use FastAPI with uvicorn, the checkout freeze Vikram (CTO) saw is automatically fixed. Agree or disagree? Type A or D."</span>
  - `[EXPECTED]` Many type A.
- `[REVEAL]` Disagree. ASGI allows the app to pause while waiting. But if the code we write inside still waits the old way, our waiter is again stuck at the kitchen door. FastAPI gives us the possibility, not the guarantee. How to write code that really pauses and lets others go ahead is the whole of Class 4. Keep this question in mind till then.

<span style="background-color: Blue;color:White;">Animation - The waiter who waits: WSGI vs ASGI [ANIMATION] - Open the animation</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">Play this right after the reveal, as the recap of WSGI vs ASGI. Share the tab and move with Next or the right arrow key. Don't press Play; it moves too fast to talk over. 8 steps, about 3 minutes. Stop at step 3 and ask before you show step 4.</span>

**Before hitting play**

- `[SAY]` Same three requests, two worlds. Top lane is WSGI, bottom lane is ASGI. Watch how long B has to wait in each.

**Step by step**

- Step 1 - Three requests arrive together. `[SAY]` A creates an order and calls ShipFast, which takes 8 seconds. B and C only read an order: half a second each.
- Step 2 - WSGI: A calls ShipFast and waits. `[SAY]` See the pink striped bar. The worker is doing nothing, just waiting. The waiter at the kitchen door.
- Step 3 - B and C wait in the queue. <span style="background-color: red;color: White;">`[ASK]` "B needs only half a second. When will B finish?"</span> `[EXPECTED]` After A, around 9 seconds.
- Step 4 - Finally the worker is free. `[SAY]` B done at 9.1 seconds for a half-second job. This is the checkout freeze Vikram (CTO) told us about.
- Step 5 - ASGI: A calls ShipFast and pauses. `[SAY]` Bottom lane now. A pauses while it waits, and the app is free for others. The smart waiter.
- Step 6 - B and C go ahead during the pause. `[SAY]` B done at 0.8 seconds, C at 1.3 seconds. Compare with 9.1 and 9.6 in the top lane.
- Step 7 - ShipFast replies, A resumes. `[SAY]` A continues from where it paused and finishes. Same work, nobody waited for no reason.
- Step 8 - Only if our code pauses politely. `[SAY]` Read the pink note aloud. ASGI makes pausing possible, not automatic. Class 4 shows how.

### What FastAPI itself is made of

- `[SAY]` One last thing before we draw the full picture. FastAPI is also not written from zero. Remember our list of seven jobs that every endpoint needs? FastAPI's creator took two existing libraries that already did most of those jobs very well, and joined them together.
- `[BOARD]`

```
Starlette = a library for the web jobs: routing (which function handles which URL),
            reading requests, sending responses.        -> jobs 1, 5, 6 from our list
Pydantic  = a library for the data jobs: checking data against rules,
            converting JSON to Python objects and back.  -> jobs 2, 3, 4 from our list
FastAPI   = Starlette + Pydantic joined together, plus automatic documentation
            (job 7) and a very simple way to write endpoints.
```

- `[SAY]` Why should you care? Because when something goes wrong, the error messages will often mention Starlette or Pydantic by name. Now you'll know which part of FastAPI is talking.

### The full picture we'll run today

<span style="background-color: Blue;color:White;">Animation - One request, two programs [ANIMATION] - Open the animation</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">Play this first, then draw the board below and leave it up for the rest of the class. Later today, the Starlette error trap points back to this picture. 8 steps, about 3 minutes. Use Next or the right arrow key.</span>

**Before hitting play**

- `[SAY]` Let's follow one request, GET /v1/orders/104223, from the caller all the way to our function and back. Pink dot is the request. Teal dots are the answer coming back.

**Step by step**

- Step 1 - Two programs work together. `[SAY]` Caller on the left. uvicorn, the server program, in the middle. Our FastAPI application on the right.
- Step 2 - The request reaches uvicorn. `[SAY]` uvicorn listens on port 8000. It accepts the connection and reads the raw HTTP: method, path, headers.
- Step 3 - Handed over through ASGI. <span style="background-color: red;color: White;">`[ASK]` "In our socket and plug story, which one is uvicorn?"</span> `[EXPECTED]` The socket.
- Step 4 - Starlette finds the route. `[SAY]` The web job: which function handles this method and path? get_order.
- Step 5 - Pydantic checks the data. `[SAY]` The data job: the text "104223" becomes the number 104223. "abc" would stop right here with a 422.
- Step 6 - Our function runs. `[SAY]` Only now does our code run. It does only Meridian's part.
- Step 7 - The answer goes back. `[SAY]` Dict to JSON, status 200, and uvicorn sends the bytes back.
- Step 8 - Who does what. <span style="background-color: red;color: White;">`[ASK]` "So, is FastAPI a web server?"</span> `[EXPECTED]` No. It runs inside one.

- `[BOARD]` Draw this and leave it up for the rest of the class:

```
Caller (curl, Postman, Cartwave, the Meridian website)
        |  HTTP request over the network
        v
uvicorn          -> the server program (an ASGI server). Listens on a port, speaks HTTP.
        |  ASGI (the agreed specification: the "pin shape")
        v
FastAPI app      -> our application, built on two libraries:
   Starlette     -> web jobs: routing, requests, responses
   Pydantic      -> data jobs: checking data, converting to and from JSON
        |
        v
Our functions    -> Meridian's business logic: create an order, get an order, cancel it
```

- <span style="background-color: red;color: White;">`[ASK]` "A very common interview question: 'Is FastAPI a web server?' What will you say?"</span>
  - `[EXPECTED]` No. FastAPI is a framework for writing the application. uvicorn is the server program that runs it.
- `[SAY]` Perfect answer. And in production we don't run just one worker. We run several uvicorn workers, so that more requests are handled in parallel. We'll set that up when we talk about scaling.

---
title: Quiz 1 Who does what
description: Identifying which component accepts network connections and reads raw HTTP
duration: 120
card_type: quiz_card
---

# Question

Meridian's operations team says: "During the sale, new connections to the Order Service were being refused. The requests never even reached our order code." Which component's job is it to accept network connections and read the raw HTTP?

# Choices

- [ ] A) The FastAPI app's routing layer
- [ ] B) Pydantic, which checks the request data
- [x] C) uvicorn, the ASGI server
- [ ] D) The create_order function in our code

---
title: Quiz Explanation Quiz 1 Who does what
description: Explanation for Quiz 1 on server program vs application responsibilities
duration: 120
card_type: cue_card
---

## <span style="color: skyblue;">Quiz Explanation</span>

**Correct answer: C - uvicorn, the ASGI server**

`[REVEAL]` C. Accepting connections and reading HTTP is the server program's job. FastAPI's routing, Starlette and Pydantic only see a request after uvicorn has accepted it and read it. So as an FDE, this tells you where to look first: the server program's settings and the number of workers, not our Python functions.

`[CHECK]` "Thumbs up if you can explain WSGI vs ASGI using the waiter story."

---
title: Part 3 Setup and the first endpoint
description: Setting up a virtual environment, writing the first FastAPI endpoint, and running with fastapi dev
duration: 780
card_type: cue_card
---

## <span style="color: skyblue;">Part 3 - Setup and the first endpoint</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">0:35-0:48. Goal: everyone has a running FastAPI app and understands every line of it. Learners code along from here till the end of class. If someone's install fails, don't debug it live. Ask them to follow your screen and fix it in the break.</span>

### Virtual environment: a separate tiffin box for each project

- <span style="background-color: red;color: White;">`[ASK]` "Quick situation. Meridian's old Order Service needs an old version of FastAPI. Our v2 needs the newest version. Both projects are on your laptop. You install FastAPI once for the whole laptop. What problem will you face?"</span>
  - `[EXPECTED]` They will clash. Upgrading for one project will break the other.
- `[SAY]` Exactly. It's like packing dal and kheer in the same tiffin box. Everything mixes. So each project gets its own box.
- `[BOARD]`

```
Virtual environment (venv) = a separate folder of installed Python packages for ONE project.
                             Packages installed inside it don't affect any other project.
```

- `[DEMO]` In a new folder called meridian-v2, run:

```bash=
python3 -m venv .venv                 # create the box (needs Python 3.11 or newer)
source .venv/bin/activate             # macOS / Linux: open the box
.venv\Scripts\activate                # Windows: open the box
pip install "fastapi[standard]"       # install FastAPI with its standard extras
```

- `[SAY]` Two small notes. First, fastapi[standard] means FastAPI plus a standard set of extra packages. It includes uvicorn, the server program we talked about, the fastapi command, and a few helpers we'll use today, like email checking. Second, keep the double quotes. On a Mac, the terminal treats square brackets as special characters, so without quotes the command fails.

### Hello, Meridian

- `[DEMO]` Create a file called main.py. Type it line by line, don't paste:

```python=
from fastapi import FastAPI

app = FastAPI(title="Meridian Order Service v2", version="0.1.0")


@app.get("/")
def hello():
    return {"message": "Hello, Meridian!"}
```

- `[SAY]` Line 3 creates our application object, app. The title and version are just labels. They'll show up in the documentation page later.
- <span style="background-color: red;color: White;">`[ASK]` "Five lines of code. Which line looks strange or new to you?"</span>
  - `[EXPECTED]` The `@app.get("/")` line.
- `[SAY]` That line with `@` is called a decorator. Let me explain it with something from your society. At the society gate, the guard keeps a register. In it he writes: "Delivery for flat 104? Call Mr. Sharma." Mr. Sharma doesn't stand at the gate all day. But whenever a delivery comes for flat 104, the guard knows exactly whom to call.
- `[SAY]` `@app.get("/")` is that register entry. It tells FastAPI: "Whenever a GET request comes for the path /, call the function hello." And hello doesn't wait anywhere. FastAPI calls it when the request comes. Remember the Uber driver? Same idea.
- `[BOARD]`

```
Decorator      = a function that takes your function and does something with it.
                 It is written with @ on the line just above the def.
                 @app.get("/") registers hello() as the function that handles GET /.
Path operation = one path + one HTTP method.
                 GET / is one path operation. POST /v1/orders is another.
                 (FastAPI's docs call the URL path a "path" and the HTTP method an "operation".)
Path operation function = the function that handles that path operation. Here: hello().
```

- <span style="background-color: red;color: White;">`[ASK]` "Our function returns a Python dictionary. But HTTP can only carry text over the network. So who converts the dictionary into text?"</span>
  - `[EXPECTED]` FastAPI.
- `[SAY]` Yes. FastAPI converts it into JSON. We've been using the word JSON since last class, so let's define it properly now.
- `[BOARD]`

```
JSON (JavaScript Object Notation) = a text format for sending data.
  It is built from: objects  { "key": value }
                    arrays   [ value, value ]
                    strings, numbers, true / false, and null
  Almost every programming language can read and write it. That's why APIs use it.
```

### Run it

- `[DEMO]` In the terminal:

```
$ fastapi dev main.py
 Starting FastAPI in development mode
 Using import string: main:app
 Server started at [http://127.0.0.1:8000](http://127.0.0.1:8000)
 Documentation at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
INFO:     Will watch for changes in these directories: ['/.../meridian-v2']
INFO:     Uvicorn running on [http://127.0.0.1:8000](http://127.0.0.1:8000) (Press CTRL+C to quit)
INFO:     Started reloader process [261] using WatchFiles
INFO:     Application startup complete.
```

- <span style="background-color: red;color: White;">`[ASK]` "Read these lines. Which name from our big picture on the board can you see?"</span>
  - `[EXPECTED]` Uvicorn.
- `[SAY]` Right. So fastapi dev is just a friendly starter command. Underneath, uvicorn, the server program, is running our app. Let me explain the other lines also:
  - main:app means: "in the file main.py, use the variable named app".
  - "Will watch for changes" and "reloader process" mean: whenever you save the file, the server restarts by itself with your new code. We'll come back to this.
- `[SAY]` You'll also see this older command in many projects. It does the same thing: `uvicorn main:app --reload`.
- <span style="background-color: red;color: White;">`[ASK]` "Now, what is 127.0.0.1? And what is 8000?"</span>
- `[SAY]` Think of a big apartment complex. The IP address is the address of the whole building. The port is the flat number inside it. One computer runs many programs that talk over the network, and each program listens on its own port, its own flat number.
- `[BOARD]`

```
127.0.0.1 = "localhost" = this same computer.
            Only programs running on your own laptop can reach it.
Port      = a numbered door on a computer. One program listens on one door.
            Our app: 8000.   PostgreSQL database (Class 5): 5432.   HTTPS websites: 443.
Hot reload (development mode only)
          = the server restarts by itself whenever you save a file.
            Very handy while learning. Never used in production.
```

- `[DEMO]` Open a second terminal and call our endpoint:

```
$ curl -i [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
HTTP/1.1 200 OK
date: ...                       (date and content-length lines trimmed here)
server: uvicorn
content-type: application/json
{"message":"Hello, Meridian!"}
```

- <span style="background-color: red;color: White;">`[ASK]` "Compare this with our naive server. There, we wrote the status code and the Content-Type header ourselves. Did we write them here?"</span>
  - `[EXPECTED]` No. FastAPI added them for us.
- `[SAY]` And look at the server: uvicorn header. Proof that uvicorn is the one replying on the network.
- `[DEMO]` Open http://127.0.0.1:8000/docs in the browser. Just show that the page exists. Say: "We wrote zero lines of code for this page. We'll come back to it at the end of class."
- `[CHECK]` "Type 'running' in chat once you see Hello, Meridian. If you're stuck, type 'stuck' with your error."

---
title: Part 4 Path and query parameters
description: Turning path placeholders into code, type hints, query filters, enums, and the route order trap
duration: 1200
card_type: cue_card
---

## <span style="color: skyblue;">Part 4 - Path and query parameters</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">0:48-1:08. Goal: learners turn {order_id} from last class into real code, see that type hints make FastAPI convert and check values, write query filters, and learn the route order trap. Put last class's endpoint table on screen now.</span>

### From the board to code

- `[SAY]` Remember the endpoint table we designed last class? Today it becomes real code. Here it is again.
- `[BOARD]`

```
METHOD  URL PATTERN                     EXAMPLE CALL
POST    /v1/orders                      /v1/orders
GET     /v1/orders                      /v1/orders?status=paid
GET     /v1/orders/{order_id}           /v1/orders/104223
GET     /v1/orders/{order_id}/items     /v1/orders/104223/items
POST    /v1/orders/{order_id}/cancel    /v1/orders/104223/cancel
```

- `[SAY]` We don't have a database yet. That comes in Class 5. So for today, our "database" is just a Python dictionary that lives in the program's memory. We'll call it our in-memory store. Let's put two sample orders in it and write "get one order".
- `[DEMO]` Add to main.py:

```python=
ORDERS = {
    104223: {"order_id": 104223, "status": "placed",  "channel": "website",  "total": 4999},
    104224: {"order_id": 104224, "status": "shipped", "channel": "cartwave", "total": 1598},
}


@app.get("/v1/orders/{order_id}")
def get_order(order_id):
    return ORDERS.get(order_id)
```

- `[SAY]` See two things here. In the path, we wrote `{order_id}`. And our function has a parameter with exactly the same name, `order_id`. That's how FastAPI connects them. It takes that piece of the URL and passes it into our function.
- `[BOARD]`

```
Path parameter = a variable part of the URL path that tells WHICH resource we want.
                 /v1/orders/104223 -> order_id = 104223
```

- <span style="background-color: red;color: White;">`[TRAP]` `[ASK]` "Now predict. curl http://127.0.0.1:8000/v1/orders/104223. What comes back?"</span>
  - `[EXPECTED]` Order 104223.
- `[DEMO]` It returns null, with status 200.
- <span style="background-color: red;color: White;">`[ASK]` "But 104223 is right there in our dictionary. Why null? Hint: think about what a URL is made of."</span>
- `[PAUSE]`
- `[EXPECTED]` Someone gets it: "A URL is text. So order_id is the text '104223', but the dictionary key is the number 104223."
- `[REVEAL]` Exactly. Everything in a URL is text. And for Python, the text "104223" and the number 104223 are not the same thing. In our naive server, we fixed this by hand with int(parts[2]). So should we write int(order_id) here also?
- `[SAY]` No need. We just tell FastAPI what type we expect.
- `[DEMO]` Change just one thing:

```python=
@app.get("/v1/orders/{order_id}")
def get_order(order_id: int):
    return ORDERS.get(order_id)
```

- `[DEMO]` Now /v1/orders/104223 returns the order. Then try /v1/orders/abc:

```
HTTP/1.1 422 Unprocessable Content
{"detail":[{"type":"int_parsing","loc":["path","order_id"],
  "msg":"Input should be a valid integer, unable to parse string as an integer","input":"abc"}]}
```

- <span style="background-color: red;color: White;">`[ASK]` "Remember what our naive server did for abc? Empty reply. What is different now?"</span>
  - `[EXPECTED]` No crash. A proper 422. It even says which value was wrong and why.
- `[SAY]` See how much we got from writing just `: int`. Three things. One, conversion: the text becomes a number. Two, checking: anything that isn't a number is rejected. Three, a clear error message. And look at loc, short for location. It says where the bad value was: in the path, in order_id. Keep this error shape in mind. Later today we'll change it into Meridian's own error format.
- `[SAY]` That `: int` is called a type hint. Let's define it properly.
- `[BOARD]`

```
Type hint = a label in Python code that says what type a value should be.
            Example: order_id: int
            Python itself IGNORES type hints when the program runs. For Python, they are just notes.
            FastAPI READS them and acts on them: convert the value, check it, document it.
```

- <span style="background-color: red;color: White;">`[ASK]` "Interview trap question. 'Python checks type hints when the program runs.' True or false?"</span>
  - `[EXPECTED]` False. Python doesn't check them. FastAPI, with Pydantic's help, checks them.
- <span style="background-color: red;color: White;">`[ASK]` "One more thing. /v1/orders/999 still gives null with status 200. That's the same bug our naive server had. Should we fix it right now?"</span>
- `[SAY]` Not yet. We'll fix it properly later today, when we learn error handling. For now, write on the side of the board: "999 -> null, fix later".

### Query parameters: for filtering a list

- `[SAY]` Next, "list orders". Divya Nair, Meridian's Head of Channels, wants a screen that shows only Cartwave orders. Remember, last class we designed URLs like GET /v1/orders?status=paid&channel=cartwave.
- <span style="background-color: red;color: White;">`[ASK]` "In that URL, where does channel=cartwave sit?"</span>
  - `[EXPECTED]` After the question mark.
- `[BOARD]`

```
Query parameters = key=value pairs that come after the ? in a URL, joined with &.
                   Used to filter, sort or page through a list.
                   Example: /v1/orders?status=paid&channel=cartwave&limit=20

Path parameter   -> tells WHICH one resource:     /v1/orders/104223
Query parameter  -> tells HOW to fetch a list:    /v1/orders?channel=cartwave
```

- `[DEMO]`

```python=
@app.get("/v1/orders")
def list_orders(status: str | None = None, channel: str | None = None, limit: int = 20):
    result = list(ORDERS.values())                  # all orders, as a list
    if status:
        result = [o for o in result if o["status"] == status]
    if channel:
        result = [o for o in result if o["channel"] == channel]
    return result[:limit]                           # only the first `limit` orders
```

- <span style="background-color: red;color: White;">`[ASK]` "There is no {status} in the path here. So how does FastAPI know that status should come from the query part of the URL?"</span>
- `[SAY]` FastAPI follows a simple rule. If a function parameter's name appears in the path, it's a path parameter. If it does not appear in the path, and it's a simple type like str or int, it's a query parameter.
- `[SAY]` And what about `str | None = None`? `str | None` means "either a string, or nothing". And `= None` means: if the caller doesn't send it, use None. So it becomes optional.
- <span style="background-color: red;color: White;">`[TRAP]` `[ASK]` "Now, suppose I change the first parameter to just status: str, without = None. And the dashboard calls /v1/orders without any status. What happens?"</span>
  - `[EXPECTED]` Mixed: "all orders", "status will be None", "some error".
- `[REVEAL]` A 422 error, with "msg": "Field required" and "loc": ["query", "status"]. The rule: no default value means the parameter is required. Put the `= None` back.
- `[SAY]` A small side note for people who know Python well. You can't try this by just removing `= 20` from limit. Python itself doesn't allow a parameter without a default after parameters that have defaults. It gives a SyntaxError before FastAPI even runs.
- <span style="background-color: red;color: White;">`[ASK]` "Now, someone calls ?limit=1000000. Or ?limit=0. Any problem?"</span>
  - `[EXPECTED]` One million orders in one response. The same problem as the 4 lakh orders we discussed last class.
- `[SAY]` So we need rules on limit itself. FastAPI gives us a helper called Query exactly for this. It lets us add rules to a query parameter.
- `[DEMO]`

```python=
from fastapi import Query

limit: int = Query(default=20, ge=1, le=100)    # ge = greater than or equal, le = less than or equal
```

```
$ curl -i "[http://127.0.0.1:8000/v1/orders?limit=0](http://127.0.0.1:8000/v1/orders?limit=0)"
HTTP/1.1 422 Unprocessable Content
... "loc":["query","limit"], "msg":"Input should be greater than or equal to 1" ...
```

### Enum: allow only a fixed list of values

- <span style="background-color: red;color: White;">`[ASK]` "Remember order 104302 from the start of class, with the channel flipkart? With channel: str, will ?channel=flipkart be rejected?"</span>
  - `[EXPECTED]` No. Any text is a valid str.
- <span style="background-color: red;color: White;">`[ASK]` "So what would you do? Drop your ideas."</span>
  - `[EXPECTED]` "Add an if-check against a list." "Keep a list of allowed values."
- `[SAY]` Very close. Python has a ready-made type for exactly this: a fixed list of allowed values.
- `[BOARD]`

```
Enum = a type that has a fixed list of allowed values. Any other value is invalid.
```

```python=
from enum import Enum


class Channel(str, Enum):          # str = each value is also a normal string
    website = "website"
    cartwave = "cartwave"
    pressshop = "pressshop"
    alpenmarkt = "alpenmarkt"


def list_orders(status: str | None = None, channel: Channel | None = None, limit: int = Query(default=20, ge=1, le=100)):
```

- `[SAY]` Why `(str, Enum)` and not just `Enum`? Because we want each channel to also behave like normal text. So it can be compared with the text stored in our orders, and it goes into JSON as plain text.
- `[DEMO]` `?channel=flipkart` now returns 422 with "Input should be 'website', 'cartwave', 'pressshop' or 'alpenmarkt'".
- `[SAY]` And the documentation page will now show a dropdown with exactly these four values. One type hint, doing three jobs again: convert, check, document.

### The route order trap

- `[SAY]` Divya (Head of Channels) asks for one more small thing: the total count of orders. A teammate adds this new endpoint below get_order in the file:

```python=
@app.get("/v1/orders/stats")
def order_stats():
    return {"count": len(ORDERS)}
```

- <span style="background-color: red;color: White;">`[TRAP]` `[ASK]` "GET /v1/orders/stats. What comes back?"</span>
  - `[EXPECTED]` `{"count": 2}`.
- `[DEMO]`

```
HTTP/1.1 422 Unprocessable Content
{"detail":[{"type":"int_parsing","loc":["path","order_id"],
  "msg":"Input should be a valid integer, unable to parse string as an integer","input":"stats"}]}
```

- <span style="background-color: red;color: White;">`[ASK]` "The error is about order_id. But we called stats. Why is get_order even involved here?"</span>
- `[PAUSE]`
- `[EXPECTED]` "Because stats matched {order_id} first."
- `[REVEAL]` Exactly. FastAPI checks the routes in the order you wrote them, from top to bottom. The first path that matches, wins. `/v1/orders/{order_id}` matches `/v1/orders/stats`, with `order_id = "stats"`. Then the int check fails, and we get 422. The order_stats function never even gets a chance.
- <span style="background-color: red;color: White;">`[ASK]` "So how do we fix it?"</span>
  - `[EXPECTED]` Move stats above get_order.
- `[BOARD]` Rule: write fixed paths before paths with parameters. `/v1/orders/stats` must come above `/v1/orders/{order_id}`.
- `[SAY]` On a client project, this bug usually shows up as "the stats endpoint is randomly returning 422". Now you can spot it in ten seconds.

<span style="background-color: Blue;color:White;">Animation - The route order trap [ANIMATION] - Open the animation</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">Play this right after the reveal, so learners see the top-to-bottom matching. 7 steps, about 2 minutes. The Copy code button under the animation copies the fixed route order, ready to paste into main.py.</span>

**Before hitting play**

- `[SAY]` Three routes, in the order we wrote them. One request: GET /v1/orders/stats. Watch which route grabs it first.

**Step by step**

- Step 1 - Routes are checked top to bottom. `[SAY]` FastAPI reads our routes like a list, from the top.
- Step 2 - Route 1: no match. `[SAY]` /v1/orders has nothing after orders. Next.
- Step 3 - Route 2 matches first! `[SAY]` {order_id} is a placeholder. It matches any text, even "stats". First match wins.
- Step 4 - The int check fails. `[SAY]` That's the confusing 422 about order_id we just saw.
- Step 5 - order_stats never runs. `[SAY]` The route we wanted was never even checked.
- Step 6 - The fix: fixed paths first. `[SAY]` Watch the two rows swap places. Fixed path above, placeholder below.
- Step 7 - Same request, right answer. `[SAY]` Now stats matches exactly, and /v1/orders/104223 still reaches get_order.

---
title: Quiz 2 Required or optional
description: Checking whether a query parameter without a default value is required
duration: 120
card_type: quiz_card
---

# Question

A teammate writes this endpoint:

`@app.get("/v1/orders")` - `def list_orders(channel: str, limit: int = 20): ...`

A dashboard calls `GET /v1/orders?limit=5`. What happens?

# Choices

- [x] A) 422, because channel is a required query parameter
- [ ] B) 200, with the orders from every single channel
- [ ] C) 200, with channel automatically set to None
- [ ] D) 404, because no route matches a request without channel

---
title: Quiz Explanation Quiz 2 Required or optional
description: Explanation for Quiz 2 on required query parameters
duration: 120
card_type: cue_card
---

## <span style="color: skyblue;">Quiz Explanation</span>

**Correct answer: A - 422, because channel is a required query parameter**

`[REVEAL]` A. A query parameter with no default value is required. If it's missing, FastAPI returns 422 "Field required". D sounds possible, but FastAPI matches routes using only the path. Query parameters never decide which route runs. To make channel optional, write `channel: str | None = None`.

`[CHECK]` "Thumbs up if the difference between path and query parameters is clear, and why route order matters."

---
title: Break
description: Eight minute break before request bodies and Pydantic
duration: 480
card_type: cue_card
---

## <span style="color: skyblue;">Break - 1:08-1:16</span>

- `[SAY]` Let's take an eight-minute break. If your app is not running yet, use the break. Put your error in the chat and we'll fix it together.

---
title: Part 5 Request bodies from an if else pile to Pydantic
description: Replacing manual dict checks with Pydantic BaseModel, Field, nested models, coercion, extra fields, and validators
duration: 1800
card_type: cue_card
---

## <span style="color: skyblue;">Part 5 - Request bodies: from an if-else pile to Pydantic</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">1:16-1:46. This is the heart of the class. Goal: learners first write the if-else checks themselves and feel why that approach fails. Then Pydantic replaces it. Then three behaviours that surprise people and that interviewers love: coercion, extra fields, custom validators. Go from the simplest approach to the best one. Don't skip the if-else pile. Feeling that pain is the whole point.</span>

### Step 1 - The simplest version: accept whatever comes

- `[SAY]` Now let's build POST /v1/orders, which creates an order. For a GET, the information was in the URL. But for creating an order, the caller sends the order details in the request body, as JSON.
- <span style="background-color: red;color: White;">`[ASK]` "What's the simplest Python type you can think of to receive a JSON object?"</span>
  - `[EXPECTED]` A dictionary.
- `[DEMO]`

```python=
@app.post("/v1/orders")
def create_order(order: dict):
    return order
```

- `[DEMO]` Send the bad data of order 104303 (minus quantity), and also add a sneaky price, the way we sent the ₹1 sneakers from the terminal last class:

```
$ curl -X POST [http://127.0.0.1:8000/v1/orders](http://127.0.0.1:8000/v1/orders) -H "Content-Type: application/json" \
    -d '{"sku": "CAP-RED", "quantity": -5, "price": 1}'
{"sku":"CAP-RED","quantity":-5,"price":1}          <- status 200
```

- `[SAY]` Accepted. Minus five caps, at one rupee. Why? Because dict means "any JSON object at all". FastAPI did read the JSON for us. But it can't check rules that we never told it about.

### Step 2 - The obvious fix: write the checks ourselves

- <span style="background-color: red;color: White;">`[ASK]` "Okay FDE, you are writing the checks now. Look at the five bad orders from the start of class. Write in chat every check you would add."</span>
  - `[EXPECTED]` Email should have @ and a domain. Channel should be from the allowed list. Quantity should be more than 0. Pincode should be 6 digits. At least one item should be there.
- `[DEMO]` Write it the way most people would write it the first time. Let them feel how long it becomes:

```python=
@app.post("/v1/orders")
def create_order(order: dict):
    if "customer_email" not in order or "@" not in order["customer_email"]:
        return {"error": "bad email"}
    if order.get("channel") not in ["website", "cartwave", "pressshop", "alpenmarkt"]:
        return {"error": "bad channel"}
    if not order.get("items"):
        return {"error": "no items"}
    for item in order["items"]:
        if not isinstance(item.get("quantity"), int) or item["quantity"] <= 0:
            return {"error": "bad quantity"}
    addr = order.get("shipping_address") or {}
    pin = str(addr.get("pincode", ""))
    if len(pin) != 6 or not pin.isdigit():
        return {"error": "bad pincode"}
    # ... and still more: city, address line, SKU, email domain, maximum quantity ...
    return order
```

- <span style="background-color: red;color: White;">`[ASK]` "It works, more or less. Now tell me everything that's wrong with this approach. Be very harsh."</span>
- `[PAUSE]` Let the chat fill up. Then collect the answers on the board.
- `[BOARD]`

```
What's wrong with the if-else pile:
1. Status 200 for every error        -> the same "200 with an error inside" lie
2. It stops at the FIRST error       -> the caller fixes one field, sends again, finds the next error.
                                        Like a government office that returns your form
                                        for one mistake at a time.
3. Copy-paste in every endpoint      -> "change address" will need the pincode check again
4. Easy to miss a check              -> "asha@" passes, because it does contain an @
5. The rules live only inside code   -> the website team or Cartwave's developer can't see them
6. It's still a plain dict           -> a typo like order["qantity"] crashes only when the code runs,
                                        and the code editor can't help you
```

- <span style="background-color: red;color: White;">`[ASK]` "So what's a better way? Think about any form you've filled, say a bank account opening form. How does the bank make its rules clear to you?"</span>
  - `[EXPECTED]` The form itself has boxes and rules printed on it. "6-digit PIN code", "date in DD/MM/YYYY".
- `[SAY]` Exactly. The form describes the shape of the data once. The bank clerk checks your whole form against it, and gives back all the mistakes in one go. We need the same thing. Describe the shape of an order once, and let something check every request against it.

### Step 3 - The better way: describe the shape once

- `[SAY]` That "something" is Pydantic, the data library inside FastAPI that we met earlier today. First, a few words we'll use again and again.
- `[BOARD]`

```
Schema         = a description of the shape of data: which fields, which types, which rules.
Validation     = checking incoming data against the schema, and rejecting what doesn't fit.
Pydantic model = a Python class that IS the schema. It inherits from BaseModel and lists
                 the fields with type hints. Pydantic then checks any data we give it.
Parsing        = JSON text -> a checked Python object.
Serialization  = a Python object -> JSON text (for the response).
```

- `[DEMO]` Start with just one item of an order:

```python=
from pydantic import BaseModel, Field


class OrderItem(BaseModel):
    sku: str
    quantity: int = Field(gt=0, le=10)      # gt = greater than, le = less than or equal
```

- `[SAY]` Read it like the bank form: "SKU is text. Quantity is a whole number, more than 0, at most 10." The type hint gives the type. Field(...) adds extra rules on top of the type.
- <span style="background-color: red;color: White;">`[ASK]` "Why at most 10? Who should decide that number?"</span>
- `[SAY]` No real customer needs 500 caps in one order. So a limit like this is a cheap guard against fraud and mistakes. But the number itself must come from asking Karthik Menon, Meridian's Head of Fulfilment. Not from our guess. As an FDE, you ask the business before you put a number in code.
- <span style="background-color: red;color: White;">`[ASK]` "Now, an order also has a shipping address. And the address itself has a line, a city and a pincode. How would you model a thing inside another thing?"</span>
  - `[EXPECTED]` Make another class. A model inside a model.
- `[DEMO]`

```python=
from pydantic import EmailStr


class Address(BaseModel):
    line1: str = Field(min_length=3, max_length=200)
    city: str = Field(min_length=2)
    pincode: str = Field(pattern=r"^[1-9][0-9]{5}$")   # 6 digits, can't start with 0


class OrderCreate(BaseModel):
    customer_email: EmailStr
    channel: Channel                       # the Enum we wrote for the list filter
    items: list[OrderItem] = Field(min_length=1)
    shipping_address: Address              # a model inside a model


@app.post("/v1/orders")
def create_order(order: OrderCreate):
    return order
```

- `[SAY]` Let me explain each new thing here:
  - Address used inside OrderCreate is called a nested model. Pydantic checks the inside also, all the way down.
  - EmailStr is a ready-made type that checks for a proper email format. It comes with fastapi[standard].
  - The pincode rule is a regular expression (regex): a small language for describing the shape of text. `^` means start, `[1-9]` means one digit from 1 to 9, `[0-9]{5}` means exactly five more digits, `$` means end. So: six digits, not starting with 0.
- <span style="background-color: red;color: White;">`[ASK]` "Why is pincode a str and not an int? It's a number, na?"</span>
  - `[EXPECTED]` Not sure. Some say "it should be int".
- `[SAY]` Tell me, do you ever add two pincodes? Or multiply them? No. And in many countries, codes start with 0, and an int would silently remove that 0. So the rule of thumb: if you don't do maths on it, keep it as text. Phone numbers, pincodes, order references.
- `[DEMO]` Now send the problems of orders 104301, 104302, 104303 and 104304, all together in one request:

```json=
{"customer_email": "asha@", "channel": "flipkart", "items": [{"sku": "SNK-WHT-42", "quantity": -2}], "shipping_address": {"line1": "12 MG Road", "city": "Bengaluru", "pincode": "56001"}}
```

- `[SAY]` Status 422, with all four errors in one response. Here's a summary of the detail list. Each entry has loc, the exact place of the problem, and msg, the reason:

```
body.customer_email             value is not a valid email address: There must be something after the @-sign.
body.channel                    Input should be 'website', 'cartwave', 'pressshop' or 'alpenmarkt'
body.items.0.quantity           Input should be greater than 0
body.shipping_address.pincode   String should match pattern '^[1-9][0-9]{5}$'
```

- <span style="background-color: red;color: White;">`[ASK]` "And order 104305, with no items at all?"</span>
- `[DEMO]` Send `"items": []`. Result: 422, "List should have at least 1 item after validation, not 0".
- <span style="background-color: red;color: White;">`[ASK]` "Now look back at the six problems of the if-else pile on the board. How many did we just solve?"</span>
  - `[EXPECTED]` Most of them. Proper 422 status. All errors in one go. Reusable models, so "change address" can reuse Address. Nothing missed. And our function now gets a proper object, order.items[0].quantity, so the code editor can help us.
- `[SAY]` And problem 5, "the website team can't see the rules"? Wait till the end of class. These Pydantic models will appear in the documentation automatically.

<span style="background-color: Blue;color:White;">Animation - How Pydantic checks a request [ANIMATION] - Open the animation</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">Play this as the recap of the four-mistake request. It shows how Pydantic walks the model, including inside the nested models. 8 steps, about 3 minutes. The Copy code button under it copies all the models.</span>

**Before hitting play**

- `[SAY]` Left: the JSON that came in. Middle: our OrderCreate model, the shape described once. Right: what Pydantic collects. Watch it check each field, even the ones inside other models.

**Step by step**

- Step 1 - A request body arrives. `[SAY]` The same order with four mistakes.
- Step 2 - Parsing: JSON text to Python data. `[SAY]` First, the JSON text is read. Broken JSON would stop here.
- Step 3 - customer_email: EmailStr. `[SAY]` First error. But see, Pydantic doesn't stop. It keeps going.
- Step 4 - channel: Channel. `[SAY]` Second error.
- Step 5 - Inside the items list. <span style="background-color: red;color: White;">`[ASK]` "Look at the location: body.items.0.quantity. What does the 0 mean?"</span> `[EXPECTED]` The first item in the list.
- Step 6 - Inside the nested Address. `[SAY]` Pydantic goes inside the nested model too. Fourth error.
- Step 7 - All four errors, one response. `[SAY]` One 422 with all four. And create_order never runs.
- Step 8 - When everything is valid. `[SAY]` A corrected body passes every check, and our function gets a real object with real types.

### Step 4 - Three things about Pydantic that surprise everyone

**Surprise 1: coercion**

- `[SAY]` First, some context. Alpenmarkt doesn't call our API. It drops CSV files. Later in this module we'll read those files and push each row through these same Pydantic models. And in a CSV file, everything is text. So the quantity will come as the text "2", not the number 2.
- <span style="background-color: red;color: White;">`[TRAP]` `[ASK]` "Our model says quantity: int. A row comes with "quantity": "2", as text. Will Pydantic accept it or reject it? Type A for accept, R for reject."</span>
  - `[EXPECTED]` Most type R.
- `[REVEAL]` It's accepted. Pydantic converts the text "2" into the number 2. Now let's go further. Ask the class to predict each row, then show the result:

| **Sent as quantity** | **Result** |
| --- | --- |
| "2" | accepted as 2 |
| 2.0 | accepted as 2 |
| "2.5" | 422 - unable to parse string as an integer |
| "two" | 422 - unable to parse string as an integer |
| true | accepted as 1 |

- <span style="background-color: red;color: White;">`[ASK]` "Look at the last row. A partner's code has a bug and sends true. We happily ship one item. Are you comfortable with that?"</span>
- `[SAY]` This behaviour is called coercion: converting a value into the declared type, when the conversion looks safe. By default, Pydantic works in lax mode, which allows coercion. In strict mode, the type must match exactly.
- `[BOARD]`

```
Coercion  = converting the input into the declared type ("2" -> 2).
Lax mode  = Pydantic's default. Converts sensible values. Friendly with messy partner data.
Strict    = the type must match exactly. "2" is rejected.
            One field:     quantity: StrictInt            (from pydantic import StrictInt)
            Whole model:   model_config = ConfigDict(strict=True)   (from pydantic import ConfigDict)
```

```
Strict model, quantity sent as "2":
422 - "type": "int_type", "msg": "Input should be a valid integer"
```

- `[SAY]` ConfigDict is simply the place where we write settings for the whole model.
- <span style="background-color: red;color: White;">`[ASK]` "FDE decision time. For Alpenmarkt's CSV rows, lax or strict? And for Meridian's own website, whose code we control?"</span>
  - `[EXPECTED]` Lax for Alpenmarkt, because they can't change their file format. Strict for the website, because we control it.
- `[SAY]` Good thinking. There's no single right answer here. The real skill is knowing that this default exists, so it never surprises you in production.

**Surprise 2: extra fields**

- <span style="background-color: red;color: White;">`[ASK]` "Remember the ₹1 sneakers trick from last class? Someone sends "price": 1 inside an item. But our model has no price field at all. What happens?"</span>
  - `[EXPECTED]` "Error." Some say "it gets saved with price 1".
- `[REVEAL]` Neither. It is silently ignored. By default, Pydantic drops any field that is not in the model. So that fake price never even reaches our code.
- `[SAY]` But then, where does the price come from? From our side. This is the rule "the backend never trusts the frontend", written in code:

```python=
CATALOG = {"SNK-WHT-42": 4999, "TEE-BLK-M": 799, "CAP-RED": 499}   # Meridian's real prices
total = sum(CATALOG[i.sku] * i.quantity for i in order.items)
```

- <span style="background-color: red;color: White;">`[ASK]` "Should we go one step further and reject any unknown field? Pydantic can do that with model_config = ConfigDict(extra="forbid"). Then this is what comes back:"</span>

```
422 - "type": "extra_forbidden", "loc": ["body", "price"], "msg": "Extra inputs are not permitted"
```

- <span style="background-color: red;color: White;">`[TRAP]` `[ASK]` "Tomorrow Cartwave adds a new field, gift_wrap, to every order it sends us. They don't inform us. If we had set forbid, what happens to Meridian?"</span>
  - `[EXPECTED]` Every Cartwave order gets rejected with 422. Cartwave orders stop coming in.
- `[REVEAL]` Imagine this on Mega Sale day. An outage, because of a field we don't even need. Last class we said: change the contract without warning, and you break everyone. Partners do exactly this all the time.
- `[BOARD]`

```
extra = "ignore" (default) -> safe for data from partners, who add new fields without warning
extra = "forbid"           -> good for our own internal APIs; it catches typos like "qantity"
```

**Surprise 3: rules that types alone can't express**

- <span style="background-color: red;color: White;">`[ASK]` "Sometimes Cartwave sends the same SKU on two lines of one order: TEE-BLK-M quantity 1, and again TEE-BLK-M quantity 1. The warehouse hates this. Can Field(...) catch it?"</span>
  - `[EXPECTED]` No. Field checks one value. This is about the whole list.
- `[SAY]` For rules like this, Pydantic lets us attach our own checking function to the model. It's called a validator.
- `[DEMO]`

```python=
from pydantic import field_validator


class OrderCreate(BaseModel):
    ...

    @field_validator("items")             # run this check on the "items" field
    @classmethod                          # Pydantic needs this line; just write it as it is
    def no_duplicate_skus(cls, items):
        skus = [i.sku for i in items]
        if len(skus) != len(set(skus)):   # a set removes duplicates; if the size changes, there was a duplicate
            raise ValueError("same SKU appears twice; send one line with a higher quantity")
        return items
```

```
422 - "loc": ["body", "items"], "msg": "Value error, same SKU appears twice; send one line with a higher quantity"
```

- `[SAY]` About `@classmethod`: it tells Python that this check belongs to the class as a whole, not to one particular order object. Pydantic requires it for validators. Just write it.
- `[SAY]` Inside a validator, we raise ValueError with a message, and Pydantic turns it into a normal 422 entry. `@field_validator` checks one field. For rules that need two or more fields together, like "express delivery only for metro pincodes", Pydantic has `@model_validator`, which can see the whole model at once.

### Step 5 - Create the order, for real

- `[SAY]` Now let's actually save the order. One thing first: empty the ORDERS dictionary, because our two hand-written sample orders don't have an email or address, and they will cause trouble from now on.
- `[DEMO]`

```python=
from datetime import datetime, timezone

ORDERS: dict[int, dict] = {}   # start empty: the two hand-written orders have no email or address
next_id = 104223


@app.post("/v1/orders")
def create_order(order: OrderCreate):
    global next_id                         # we change next_id, which lives outside the function
    total = sum(CATALOG[i.sku] * i.quantity for i in order.items)
    record = {
        "order_id": next_id,
        "status": "placed",
        **order.model_dump(),              # copy all the order's fields into this dict
        "total": total,
        "created_at": datetime.now(timezone.utc),
        "fraud_score": 0.12,               # internal: from Meridian's fraud check
        "internal_note": "VIP customer, check stock manually",   # internal: for staff only
    }
    ORDERS[next_id] = record
    next_id += 1
    return record
```

- `[SAY]` Two new things here. `order.model_dump()` turns the checked Pydantic object back into a plain dictionary, so we can store it. And the `**` in front of it copies all its keys into our new record dictionary. Also, keep an eye on the last two fields, fraud_score and internal_note. And on the status code that comes back. Both will be problems in a few minutes.
- <span style="background-color: red;color: White;">`[ASK]` "One more case. Someone sends "sku": "XXX", which is not in our catalog. What will CATALOG["XXX"] do?"</span>
  - `[EXPECTED]` KeyError. It will crash.
- `[SAY]` And the caller gets a 500 error, even though it was the caller's mistake. Add it to the "fix later" list on the side of the board, below "999 -> null". We'll fix both together when we learn error handling.

---
title: Quiz 3 What does Pydantic do
description: Knowledge check on Pydantic default lax mode coercion for booleans
duration: 120
card_type: quiz_card
---

# Question

A model has `quantity: int` with no other settings (default lax mode). The JSON body contains `"quantity": true`. What happens?

# Choices

- [ ] A) 422, because true is a boolean and not an integer
- [x] B) Accepted, and quantity becomes 1
- [ ] C) Accepted, and quantity stays as the boolean True
- [ ] D) 500, because FastAPI cannot handle booleans here

---
title: Quiz Explanation Quiz 3 What does Pydantic do
description: Explanation for Quiz 3 on Pydantic lax mode coercion
duration: 120
card_type: cue_card
---

## <span style="color: skyblue;">Quiz Explanation</span>

**Correct answer: B - Accepted, and quantity becomes 1**

`[REVEAL]` B. In lax mode, Pydantic converts true into 1 (and false into 0). That's why fields like money and quantity are good candidates for StrictInt, when we control the caller. A would be correct only in strict mode.

`[CHECK]` "Thumbs up if you can explain coercion and the extra setting to a teammate."

---
title: Part 6 What goes out response models and status codes
description: Filtering output with response_model, separate input and output models, status codes 201 and 204, and DELETE idempotency
duration: 720
card_type: cue_card
---

## <span style="color: skyblue;">Part 6 - What goes out: response models and status codes</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">1:46-1:58. Goal: learners understand that checking the input is only half the job. They also control the output, using response_model. They pick the right success status code, and they can answer the classic interview question "is DELETE still idempotent?".</span>

### The leak

- `[DEMO]` Create a valid order. Look carefully at the response:

```json=
{"order_id": 104223, "status": "placed", "customer_email": "Asha.Rao@example.com", ..., "total": 4999, "created_at": "2026-12-08T07:58:29.431377Z", "fraud_score": 0.12, "internal_note": "VIP customer, check stock manually"}
```

- <span style="background-color: red;color: White;">`[ASK]` "Who receives this response? Think about who creates orders."</span>
  - `[EXPECTED]` The Meridian website, so the customer's browser. And Cartwave, when it sends us an order.
- <span style="background-color: red;color: White;">`[ASK]` "So the customer and Cartwave both get this. Is there anything here you wouldn't want them to see?"</span>
  - `[EXPECTED]` fraud_score and internal_note.
- <span style="background-color: red;color: White;">`[ASK]` "Apart from being embarrassing, what is the real risk? Think like an FDE. Remember last class's word, 'contract'."</span>
  - `[EXPECTED]` Fraudsters can see their own fraud score. And partners may start using these fields in their code, so we can never remove them later.
- `[SAY]` Both points are correct. Whatever you send out becomes part of your contract, whether you meant it or not. If Cartwave's code starts reading fraud_score, and next month we remove it, we break Cartwave.
- <span style="background-color: red;color: White;">`[ASK]` "So what's the quick fix?"</span>
  - `[EXPECTED]` Remove those keys before returning. `record.pop("fraud_score")`.
- <span style="background-color: red;color: White;">`[TRAP]` `[ASK]` "Okay. Now count. How many endpoints return an order?"</span>
  - `[EXPECTED]` Count with them: create, get one, list, cancel, change address. Five.
- `[SAY]` So five places where we must remember the pop. Next month someone adds a new internal field, say supplier_cost, and forgets the pop in two places. It's the same disease as the if-else pile. And the same medicine works: describe the shape once.

### The fix: a response model

- `[SAY]` Earlier we wrote a model for what comes in, OrderCreate. Now we write a model for what goes out. Only the fields listed here will ever leave our API.
- `[DEMO]`

```python=
class OrderOut(BaseModel):
    order_id: int
    status: str
    channel: Channel
    customer_email: EmailStr
    items: list[OrderItem]
    shipping_address: Address
    total: int
    created_at: datetime


@app.post("/v1/orders", response_model=OrderOut)
def create_order(order: OrderCreate):
    ...
    return record            # we still return the full dict, with fraud_score inside
```

- `[DEMO]` Create an order again. Now fraud_score and internal_note are gone from the response.
- `[SAY]` We still return the full dictionary. But FastAPI passes it through OrderOut before sending it. So only the listed fields go out.
- `[BOARD]`

```
response_model = the schema of what an endpoint SENDS back.
FastAPI takes whatever our function returns, and:
  1. FILTERS   - keeps only the fields in the model; drops everything else
  2. CHECKS    - makes sure our own output matches what we promised
  3. DOCUMENTS - shows the exact response shape on the documentation page
```

- <span style="background-color: red;color: White;">`[ASK]` "Now we have OrderCreate coming in and OrderOut going out. Two models for the same order. Why not just one Order model for both?"</span>
- `[PAUSE]`
- `[EXPECTED]` The caller shouldn't send order_id, status or total. We decide those. And we shouldn't send our internal fields out.
- `[SAY]` Exactly. If total was part of the input model, any caller could send `"total": 1`. So we keep separate input and output models. It's a very standard pattern, and interviewers ask about it.
- <span style="background-color: red;color: White;">`[ASK]` "Point 2 on the board says FastAPI checks our own output. Suppose I forget to put total in the record. What status code will the caller get?"</span>
  - `[EXPECTED]` 422.
- `[REVEAL]` 500, Internal Server Error. Remember from last class: 4xx means the caller made the mistake, 5xx means the server made the mistake. Here the caller did nothing wrong. We broke our own promise. So FastAPI refuses to send half-filled data and returns 500. And the server's terminal shows exactly which field is missing. A loud error is much better than quietly sending broken data to the Module 4 dashboard.
- `[DEMO]` Add `response_model=OrderOut` to get one order, cancel and change address. For the list endpoint, use `response_model=list[OrderOut]`, because it returns a list of orders.

### Status codes for success

- <span style="background-color: red;color: White;">`[ASK]` "Look at the status line when we create an order. What does it say? And from last class, what should it say?"</span>
  - `[EXPECTED]` It says 200 OK. It should be 201 Created.
- `[DEMO]`

```python=
@app.post("/v1/orders", response_model=OrderOut, status_code=201)
```

```
HTTP/1.1 201 Created
```

- `[SAY]` FastAPI also has named constants for status codes, like `status.HTTP_201_CREATED`, which you import with `from fastapi import status`. But be careful in our project. Our list endpoint has a query parameter that is also called status. Inside that function, the name status means the query value, which is a string or None, not FastAPI's module. So `status.HTTP_404_NOT_FOUND` written inside list_orders would crash. To keep things simple, in this class we just write the numbers. Small thing, but a real bug.
- `[DEMO]` Now delete:

```python=
@app.delete("/v1/orders/{order_id}", status_code=204)
def delete_order(order_id: int):
    del ORDERS[order_id]
```

```
$ curl -i -X DELETE [http://127.0.0.1:8000/v1/orders/104225](http://127.0.0.1:8000/v1/orders/104225)
HTTP/1.1 204 No Content
```

- `[SAY]` 204 means "done, and there is nothing to send back". No body at all.

### Idempotency, once more

- `[SAY]` Right now, if we delete the same order twice, the second call crashes, because the order is no longer in the dictionary. We'll fix that in a few minutes, and then the second call will return a clean 404. So let's think ahead about that.
- <span style="background-color: red;color: White;">`[ASK]` "First DELETE gives 204. Second DELETE gives 404. Last class we said DELETE is idempotent. So were we wrong?"</span>
  - `[EXPECTED]` Split. Many say "not idempotent, because the response changed".
- `[REVEAL]` It is still idempotent. Idempotency is about the state of the server, not about the response. After one DELETE, order 104225 is gone. After two DELETEs, it's still just gone. The end state is the same. The response is allowed to be different.
- `[SAY]` Please write this one in your interview notes. Even experienced people get it wrong.

---
title: Quiz 4 Idempotent or not
description: Checking whether DELETE remains idempotent when a retry returns 404
duration: 120
card_type: quiz_card
---

# Question

A client sends `DELETE /v1/orders/104225` and gets `204 No Content`. Its network drops before it sees the reply, so it retries the same request and gets `404 Not Found`. Is DELETE idempotent here?

# Choices

- [ ] A) No, because the two responses differ from each other
- [ ] B) No, because the second call returned an error code
- [ ] C) Only if the second call also returns 204 No Content
- [x] D) Yes, the server's end state is the same

---
title: Quiz Explanation Quiz 4 Idempotent or not
description: Explanation for Quiz 4 on DELETE idempotency
duration: 120
card_type: cue_card
---

## <span style="color: skyblue;">Quiz Explanation</span>

**Correct answer: D - Yes, the server's end state is the same**

`[REVEAL]` D. Idempotent means that repeating a request leaves the server in the same state as doing it once. The order is deleted either way. Different status codes are fine. Compare it with POST: two calls make two orders, a different end state, so POST is not idempotent.

`[CHECK]` "Thumbs up if you can explain why we keep separate input and output models."

---
title: Part 7 Errors done properly
description: Raising HTTPException and custom exceptions, exception handlers, unified error format, and the Starlette 404/405 trap
duration: 900
card_type: cue_card
---

## <span style="color: skyblue;">Part 7 - Errors done properly</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">1:58-2:13. Goal: clear the "fix later" list on the board, then make every error, from every source, come out in the error format we designed last class. The last trap (404 and 405 errors that come from Starlette) is something many working engineers don't know. Let learners get it wrong first.</span>

### The "fix later" list

- `[SAY]` We've been collecting problems on the side of the board. Let's look at them.
- `[BOARD]`

```
Fix later:
1. GET /v1/orders/999           -> 200 with null      (should be 404)
2. sku "XXX" while creating      -> KeyError, 500      (it's the caller's mistake, so it should be 4xx)
3. DELETE the same order twice   -> KeyError, 500      (should be 404)
```

- <span style="background-color: red;color: White;">`[ASK]` "Start with number 1. Inside get_order, we find out that the order doesn't exist. What do we want to happen?"</span>
  - `[EXPECTED]` Return 404 with a message.

### Exceptions and HTTPException

- `[SAY]` Let me first explain with an example from an office building. A small fire starts on the 7th floor. The person who sees it doesn't try to handle everything alone. He pulls the fire alarm. Normal work stops immediately. And the alarm reaches the people whose job is to handle fires.
- `[SAY]` Python has the same idea. It's called an exception.
- `[BOARD]`

```
Exception     = a Python object that signals "something went wrong".
                When we "raise" it, normal flow stops immediately, and it travels up
                through the functions that called this one, until something catches it and handles it.
HTTPException = FastAPI's ready-made exception that carries a status code and a message.
                Raise it anywhere, and FastAPI turns it into that HTTP response.
```

- `[DEMO]`

```python=
from fastapi import HTTPException


def get_or_404(order_id: int) -> dict:
    order = ORDERS.get(order_id)
    if order is None:
        raise HTTPException(status_code=404, detail="Order not found")
    return order


@app.get("/v1/orders/{order_id}", response_model=OrderOut)
def get_order(order_id: int):
    return get_or_404(order_id)
```

```
$ curl -i [http://127.0.0.1:8000/v1/orders/999](http://127.0.0.1:8000/v1/orders/999)
HTTP/1.1 404 Not Found
{"detail":"Order not found"}
```

- <span style="background-color: red;color: White;">`[ASK]` "Why did we raise inside get_or_404? Why not just return an error from there?"</span>
  - `[EXPECTED]` A return would only go back to get_order, and then get_order would have to check it again.
- `[SAY]` Right. raise jumps straight out, past every function, all the way to FastAPI. So now every endpoint can use get_or_404 in one line: get one order, its items, cancel, change address, delete. That also fixes number 3 on our list, because delete_order now calls get_or_404 before deleting.
- `[DEMO]` Now number 2, the unknown SKU. In create_order, before calculating the total, add:

```python=
unknown = [i.sku for i in order.items if i.sku not in CATALOG]
if unknown:
    raise HTTPException(status_code=422, detail=f"Unknown SKU: {unknown[0]}")
```

- <span style="background-color: red;color: White;">`[ASK]` "One more case. Remember Karthik Menon, Meridian's Head of Fulfilment? His problem was that a cancelled order got shipped. Let's take the opposite case: someone tries to cancel an order that has already shipped. Which status code should we return? Careful: the request itself is fine. The data is fine. The order is just in the wrong state for this action."</span>
  - `[EXPECTED]` 400? 409?
- `[SAY]` 409 Conflict. It means "your request conflicts with the current state of this resource".

```python=
@app.post("/v1/orders/{order_id}/cancel", response_model=OrderOut)
def cancel_order(order_id: int):
    order = get_or_404(order_id)
    if order["status"] == "shipped":
        raise HTTPException(status_code=409, detail="Order already shipped; cannot cancel")
    order["status"] = "cancelled"
    return order
```

- `[SAY]` This one if-statement is a small, baby version of what we'll build properly in Class 7: every allowed move from one order status to another, stored as clear rules instead of if-statements scattered everywhere.

### Three different error shapes. But one contract.

- `[SAY]` Now let's look at all the errors our API returns today, side by side.
- `[BOARD]`

```
404 from our HTTPException   {"detail": "Order not found"}
422 from Pydantic            {"detail": [{"type": ..., "loc": [...], "msg": ..., "input": ...}]}
What we designed last class  {"error": {"code": "ORDER_NOT_FOUND", "message": "...", "request_id": "..."}}
```

- <span style="background-color: red;color: White;">`[ASK]` "Imagine you are the developer on the Meridian website team, or at Cartwave. You have to write code that reads our errors. What is the problem here?"</span>
  - `[EXPECTED]` The shapes are different. detail is sometimes text and sometimes a list. And it doesn't match the format we designed last class.
- `[SAY]` Exactly. Their code would need something like "if detail is text, do this, else do that". And there's no request_id, which Farhan Khan's customer support team needs to find a request in the logs. Last class we promised one error format. A promise is a contract. Let's keep it.
- <span style="background-color: red;color: White;">`[ASK]` "So do we go into every endpoint and build the error JSON by hand?"</span>
  - `[EXPECTED]` No. Same disease again. Do it once, in one place.
- `[SAY]` Think of a hospital. An emergency can happen in any ward. But there is one emergency team, and it handles every case in the same way, with the same forms. In FastAPI, that emergency team is called an exception handler.
- `[BOARD]`

```
Exception handler = a function that FastAPI calls whenever a given type of exception
                    comes out of an endpoint. It receives the request and the exception,
                    and it builds the response.
                    We register it once, and it works for every endpoint.
```

### Step 1 - Our own exception for "order not found"

- `[SAY]` We'll create our own exception called OrderNotFound. Then one handler that turns it into our error format.
- `[DEMO]`

```python=
from uuid import uuid4
from fastapi import Request
from fastapi.responses import JSONResponse


class OrderNotFound(Exception):              # our own exception type
    def __init__(self, order_id: int):
        self.order_id = order_id


def error_body(code: str, message: str, details=None):
    body = {"error": {"code": code, "message": message, "request_id": f"req_{uuid4().hex[:6]}"}}
    if details is not None:
        body["error"]["details"] = details
    return body


@app.exception_handler(OrderNotFound)        # "whenever OrderNotFound is raised, call this"
def order_not_found_handler(request: Request, exc: OrderNotFound):
    return JSONResponse(status_code=404,
                        content=error_body("ORDER_NOT_FOUND", f"No order with ID {exc.order_id}"))
```

- `[SAY]` Let me explain the new pieces:
  - `class OrderNotFound(Exception)` creates our own type of exception, which remembers the order ID.
  - `error_body` builds the error format from last class, in one place.
  - `uuid4()` generates a random unique ID. We take its first 6 characters as a stand-in request ID.
  - `Request` is the incoming request, which FastAPI passes to the handler. `exc` is the exception that was raised.
  - `JSONResponse` lets us build a response ourselves, with our own status code and body.
- `[SAY]` And `get_or_404` now simply does `raise OrderNotFound(order_id)`. Our business code speaks Meridian's language: "order not found". The handler translates it into HTTP. The business code never worries about JSON shapes.

```
$ curl -i [http://127.0.0.1:8000/v1/orders/999999](http://127.0.0.1:8000/v1/orders/999999)
HTTP/1.1 404 Not Found
{"error":{"code":"ORDER_NOT_FOUND","message":"No order with ID 999999","request_id":"req_846e1a"}}
```

- `[SAY]` One honest note. This request_id is just a random value made at the moment of the error. A real request ID is created once, at the very start of every request, and also written into the logs, so that support can search for it. That is done by middleware: code that runs on every request, before and after our endpoint. We build that in Class 4.

### Step 2 - Validation errors in the same format

- `[SAY]` When Pydantic rejects a request, FastAPI raises its own exception called RequestValidationError. We can write a handler for that too.

```python=
from fastapi.exceptions import RequestValidationError


@app.exception_handler(RequestValidationError)
def validation_handler(request: Request, exc: RequestValidationError):
    details = [{"field": ".".join(str(p) for p in e["loc"]), "problem": e["msg"]} for e in exc.errors()]
    return JSONResponse(status_code=422,
                        content=error_body("VALIDATION_FAILED", "Request has invalid fields", details))
```

- `[SAY]` `exc.errors()` gives us the same list of errors we saw earlier, with loc and msg. We just reshape each one into a simple field and problem. `".".join(...)` turns a location like `["body", "items", 0, "quantity"]` into the text `body.items.0.quantity`.
- `[DEMO]` Send again the order with four mistakes that we used earlier:

```json=
{"error": {"code": "VALIDATION_FAILED", "message": "Request has invalid fields",
  "request_id": "req_a9dd00",
  "details": [
    {"field": "body.customer_email", "problem": "value is not a valid email address: There must be something after the @-sign."},
    {"field": "body.channel", "problem": "Input should be 'website', 'cartwave', 'pressshop' or 'alpenmarkt'"},
    {"field": "body.items.0.quantity", "problem": "Input should be greater than 0"},
    {"field": "body.shipping_address.pincode", "problem": "String should match pattern '^[1-9][0-9]{5}$'"}]}}
```

- <span style="background-color: red;color: White;">`[ASK]` "Notice we dropped Pydantic's input field from each error. Can you think why that's a good idea?"</span>
  - `[EXPECTED]` Not sure. Some say "to keep it short".
- `[SAY]` input sends back exactly what the caller sent. Now imagine a field that holds a card number or a password. Our error response, and our logs, would now contain that card number. So echo back only what is needed.

### Step 3 - All the remaining HTTPException errors

- `[SAY]` We still raise HTTPException for the unknown SKU and for cancelling a shipped order. Let's give those our format too, with one handler.
- `[DEMO]`

```python=
CODES = {404: "NOT_FOUND", 405: "METHOD_NOT_ALLOWED", 409: "CONFLICT", 422: "UNPROCESSABLE"}


@app.exception_handler(HTTPException)
def http_exception_handler(request: Request, exc: HTTPException):
    code = CODES.get(exc.status_code, "HTTP_ERROR")        # a short code for each status
    return JSONResponse(status_code=exc.status_code, content=error_body(code, str(exc.detail)))
```

- `[DEMO]` The unknown SKU and cancelling a shipped order now come back in our format. Good. Then:
- <span style="background-color: red;color: White;">`[TRAP]` `[ASK]` "So now every error is in our format. Agree? Let me try two more calls. First, a URL that doesn't exist at all: /nope. Second, PUT /v1/orders/104223, a method we never wrote for this path. Predict the response body."</span>
  - `[EXPECTED]` Our format.
- `[DEMO]`

```
$ curl -i [http://127.0.0.1:8000/nope](http://127.0.0.1:8000/nope)
HTTP/1.1 404 Not Found
{"detail":"Not Found"}

$ curl -i -X PUT [http://127.0.0.1:8000/v1/orders/104223](http://127.0.0.1:8000/v1/orders/104223)
HTTP/1.1 405 Method Not Allowed
{"detail":"Method Not Allowed"}
```

- `[SAY]` First, a new status code: 405 Method Not Allowed means "this path exists, but not with this method".
- <span style="background-color: red;color: White;">`[ASK]` "Our handler didn't run for these two. Look at the big picture still on the board. FastAPI is built on two libraries. Which one decides that /nope has no matching route?"</span>
- `[PAUSE]`
- `[EXPECTED]` Someone says: Starlette, because it does the routing.
- `[REVEAL]` Correct. Starlette raises its own HTTPException for these. FastAPI's HTTPException is a child class of Starlette's HTTPException. And a handler written for the child class does not catch the parent class. So the fix: write the handler for the parent, Starlette's version. Then it catches both.

```python=
from starlette.exceptions import HTTPException as StarletteHTTPException


@app.exception_handler(StarletteHTTPException)
def http_exception_handler(request: Request, exc: StarletteHTTPException):
    ...same body as before...
```

```
/nope                  -> 404 {"error":{"code":"NOT_FOUND","message":"Not Found","request_id":"req_61018f"}}
PUT /v1/orders/104223  -> 405 {"error":{"code":"METHOD_NOT_ALLOWED","message":"Method Not Allowed",...}}
sku "XXX"              -> 422 {"error":{"code":"UNPROCESSABLE","message":"Unknown SKU: XXX",...}}
```

- `[SAY]` FastAPI's own documentation recommends exactly this. And it's a favourite question in debugging rounds: "we added an error handler, but some 404s still look different. Why?" Now you know the answer.
- <span style="background-color: red;color: White;">`[ASK]` "And what about a real bug in our code, like a KeyError we didn't expect?"</span>
- `[SAY]` That becomes a 500. FastAPI never sends Python's error details to the caller. The full error goes only to the server's terminal and logs. We can also write a handler for plain Exception, so that 500 errors also come in our format. We'll do that in Class 4, together with request IDs and logging.

<span style="background-color: Blue;color:White;">Animation - Where does an exception go? [ANIMATION] - Open the animation</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">Play this as the recap of the whole error-handling part, before Quiz 5. Steps 1-4 show raise and handlers; steps 5-7 show the Starlette parent-class trap. 7 steps, about 3 minutes. The Copy code button copies the parent-class handler.</span>

**Before hitting play**

- `[SAY]` Left: who called whom. Middle: the handlers we registered. Right: what the caller gets back.

**Step by step**

- Step 1 - A request for a missing order. `[SAY]` FastAPI calls get_order, which calls our helper get_or_404.
- Step 2 - raise: pull the fire alarm. `[SAY]` Order 999 doesn't exist, so the helper raises OrderNotFound.
- Step 3 - The exception jumps straight up. `[SAY]` See, it skips get_order completely. That's why we raise and don't return.
- Step 4 - FastAPI finds the handler. `[SAY]` The handler for OrderNotFound builds our error format.
- Step 5 - Now a URL with no route: /nope. `[SAY]` Our functions never run. Starlette's router raises its HTTPException, the parent class.
- Step 6 - Our handler doesn't catch it. <span style="background-color: red;color: White;">`[ASK]` "Why didn't our handler run?"</span> `[EXPECTED]` It was registered for the child class only.
- Step 7 - Register the handler on the parent. `[SAY]` A handler for the parent catches both. Now every error is in our format.

---
title: Quiz 5 Which handler runs
description: Knowledge check on FastAPI HTTPException vs Starlette HTTPException handlers
duration: 120
card_type: quiz_card
---

# Question

An app registers exactly one handler, `@app.exception_handler(fastapi.HTTPException)`, which returns a custom JSON error format. A client calls a URL that has no route at all. What does the client get?

# Choices

- [x] A) A 404 in FastAPI's default {"detail": "Not Found"} format
- [ ] B) A 404 in the app's own custom error format
- [ ] C) A 500, because no exception handler matched the error
- [ ] D) A 404 response with a completely empty body

---
title: Quiz Explanation Quiz 5 Which handler runs
description: Explanation for Quiz 5 on Starlette routing exceptions
duration: 120
card_type: cue_card
---

## <span style="color: skyblue;">Quiz Explanation</span>

**Correct answer: A - A 404 in FastAPI's default {"detail": "Not Found"} format**

`[REVEAL]` A. "No such route" and "method not allowed" errors are raised by Starlette's routing, as Starlette's HTTPException. FastAPI's HTTPException is a child class of it, so a handler for the child doesn't catch the parent. Write the handler for starlette.exceptions.HTTPException to cover both.

`[CHECK]` "Thumbs up if the difference between raising an exception and handling it is clear."

---
title: Part 8 Swagger and OpenAPI the contract you get for free
description: Exploring OpenAPI, Swagger UI, ReDoc, and production documentation considerations
duration: 360
card_type: cue_card
---

## <span style="color: skyblue;">Part 8 - Swagger and OpenAPI: the contract you get for free</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">2:13-2:19. Goal: learners know the difference between OpenAPI, Swagger UI and ReDoc, and see the documentation as something an FDE hands over to the client's engineers. Do this part in the browser, not on the board.</span>

- `[SAY]` Situation. Cartwave's developer is connecting their system to our new v2. She sends you a message: "What exactly should I send to create an order? Which fields are required? And what do your errors look like?"
- <span style="background-color: red;color: White;">`[ASK]` "What will you send her?"</span>
  - `[EXPECTED]` A document. A Postman collection. A Word file with examples.
- <span style="background-color: red;color: White;">`[ASK]` "Okay. And next week we add a new field. What happens to that Word file?"</span>
  - `[EXPECTED]` It becomes outdated. Nobody remembers to update it.
- `[SAY]` Correct. Now let me show you something.
- `[DEMO]` Open http://127.0.0.1:8000/docs. Walk through it slowly:
  - Every endpoint we wrote today is listed, with its method and path.
  - Click POST /v1/orders, then the request schema. quantity shows exclusiveMinimum: 0 and maximum: 10. pincode shows our pattern. channel shows the four allowed values.
  - Click "Try it out" and send a real order from the browser. It returns 201.
  - Scroll down to Schemas: OrderCreate, OrderOut, Address, Channel. All our Pydantic models.
- <span style="background-color: red;color: White;">`[ASK]` "Remember the if-else pile, and problem number 5: 'the rules live only inside code, other teams can't see them'. Is that solved now?"</span>
  - `[EXPECTED]` Yes. Our Pydantic models became the documentation automatically.
- `[DEMO]` Now open http://127.0.0.1:8000/openapi.json. Point at the first line, `"openapi": "3.1.0"`, then at paths and at components -> schemas.
- `[SAY]` This JSON file is where the documentation page gets everything from. It has a proper name.
- `[BOARD]`

```
OpenAPI    = a standard format for describing an HTTP API in a file that both humans
             and programs can read: every path, method, parameter, request schema and response schema.
             The file is written in JSON or YAML (YAML is another text format, like JSON
             but with indentation instead of brackets).
             FastAPI generates this file from our code, at /openapi.json.
Swagger UI = an interactive web page that reads the OpenAPI file and lets you try the calls. /docs
ReDoc      = a cleaner, read-only web page built from the same file. /redoc
```

- `[SAY]` A line for your interviews: "OpenAPI is the specification. Swagger UI is a tool that displays it." People mix these two up all the time.
- <span style="background-color: red;color: White;">`[ASK]` "Why does it matter that programs can read this file? Which programs would read it?"</span>
  - `[EXPECTED]` Postman can import it. Testing tools can use it. Some tools can generate code from it.
- `[SAY]` Yes. For example, Module 4's dashboard team can generate a ready-made client library from this file. A client library is code that already knows how to call each of our endpoints. So they don't have to hand-write every call.

### Two honest gaps, so that the client doesn't find them before you

- `[SAY]` First gap. Look at the 422 response shown on /docs. It still shows FastAPI's default error shape, called HTTPValidationError, not our `{"error": ...}` format. The documentation only knows what we tell it. Properly declaring every error response, and treating this file as the official contract that must never break by accident, is what we do in Class 7.
- <span style="background-color: red;color: White;">`[ASK]` "Second gap. Meridian's security team sees this /docs page open on the production server. What will they say?"</span>
  - `[EXPECTED]` "Hide it." "Anyone can see all our endpoints."
- `[SAY]` This is a very common request from clients. Writing `FastAPI(docs_url=None, redoc_url=None)` turns off both pages. Many teams keep them on only in development and in staging. Staging means a full copy of production that is used for final testing, with no real customers. As an FDE, ask the client about this before going live, not after their security review.

---
title: Part 9 Full CRUD and why memory is not storage
description: Completing all CRUD endpoints, demonstrating in-memory data loss across restarts and workers, and full main.py reference
duration: 420
card_type: cue_card
---

## <span style="color: skyblue;">Part 9 - Full CRUD, and why memory is not storage</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">2:19-2:26. Goal: last class's endpoint table is fully running; learners write one endpoint on their own; then they watch the in-memory store lose data and explain why we need a database. The complete, tested main.py is at the end of this part. Share it after class, not before.</span>

### CRUD

- <span style="background-color: red;color: White;">`[ASK]` "Look at all our endpoints. If you group them by what they do to an order, how many kinds of actions do you see?"</span>
  - `[EXPECTED]` Create, read, change, delete.
- `[SAY]` Correct. These four have a short name that you'll hear every day.
- `[BOARD]`

```
CRUD = Create, Read, Update, Delete: the four basic things we do with stored data.
C  POST   /v1/orders                          create an order               201
R  GET    /v1/orders?channel=&status=&limit=  list orders                   200
R  GET    /v1/orders/{order_id}               get one order                 200 / 404
R  GET    /v1/orders/{order_id}/items         get its items                 200 / 404
U  PATCH  /v1/orders/{order_id}               change the shipping address   200 / 404 / 409
U  POST   /v1/orders/{order_id}/cancel        cancel it                     200 / 404 / 409
D  DELETE /v1/orders/{order_id}               delete it                     204 / 404
```

- `[SAY]` Let's quickly see "change the shipping address". Notice that it reuses the same Address model we wrote for creating an order. So the pincode rule comes free, without writing it again.
- `[DEMO]`

```python=
class AddressUpdate(BaseModel):
    shipping_address: Address


@app.patch("/v1/orders/{order_id}", response_model=OrderOut)
def update_address(order_id: int, update: AddressUpdate):
    order = get_or_404(order_id)
    if order["status"] != "placed":
        raise HTTPException(status_code=409, detail="Address can be changed only while the order is placed")
    order["shipping_address"] = update.shipping_address.model_dump()
    return order
```

- <span style="background-color: red;color: White;">`[ASK]` "If the order is already cancelled, why do we return 409 and not 422?"</span>
  - `[EXPECTED]` The new address itself is valid. The problem is the order's current state.
- `[SAY]` Exactly. Now your turn. Three minutes. Write `GET /v1/orders/{order_id}/items` on your own. Think about two things: which response_model should it have? And what happens if the order doesn't exist? Paste your function in chat when you're done.
- `[PAUSE]` Then show:

```python=
@app.get("/v1/orders/{order_id}/items", response_model=list[OrderItem])
def get_order_items(order_id: int):
    return get_or_404(order_id)["items"]
```

### The in-memory problem

- `[DEMO]` Create two orders. GET /v1/orders shows both. Now add a comment anywhere in main.py and save the file. Watch the terminal: the server restarts by itself. Then:

```
$ curl -i [http://127.0.0.1:8000/v1/orders/104223](http://127.0.0.1:8000/v1/orders/104223)
HTTP/1.1 404 Not Found
{"error":{"code":"ORDER_NOT_FOUND","message":"No order with ID 104223","request_id":"req_a067fd"}}
```

- <span style="background-color: red;color: White;">`[ASK]` "Our orders just disappeared. What happened?"</span>
  - `[EXPECTED]` Saving the file restarted the program. ORDERS is just a variable that lives in the program's memory. When the program restarts, the memory is wiped.
- <span style="background-color: red;color: White;">`[ASK]` "In production there is no automatic restart on save. So are we safe there?"</span>
  - `[EXPECTED]` No. Every new deployment restarts the program. A crash also restarts it.
- <span style="background-color: red;color: White;">`[TRAP]` `[ASK]` "One last case. Remember the workers we talked about earlier? In production we run, say, four workers, which means four copies of our app. An order is created by worker 1. The next request, to get that order, goes to worker 3. What does worker 3 say?"</span>
  - `[EXPECTED]` Some say "it finds the order". Others say 404.
- `[REVEAL]` 404. Each worker is a separate copy of the program, so each one has its own ORDERS dictionary. The customer sees "Order placed!" and then "Order not found", randomly. This is the worst kind of bug: it works perfectly on your laptop and fails in production.
- `[SAY]` And look at the line `next_id += 1`. If two requests run it at exactly the same moment, both can read the same number before either of them adds one. Two orders with the same ID. Does that remind you of Karthik Menon (Head of Fulfilment), with two orders 200 milliseconds apart? We'll handle that properly in Class 6.
- `[BOARD]` Remember from last class: The server doesn't remember. The database remembers. An in-memory store is fine for learning and for tests. Never for real orders. In Class 5 we replace this dictionary with a PostgreSQL database.

<span style="background-color: Blue;color:White;">Animation - Memory is not storage [ANIMATION] - Open the animation</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">Play this right after the multiple-workers reveal, to make it visible. 5 steps, about 2 minutes.</span>

**Before hitting play**

- `[SAY]` Four workers inside uvicorn. Each one has its own ORDERS dictionary. Watch where the two requests land.

**Step by step**

- Step 1 - Four workers, four copies. `[SAY]` Four copies of our program, four separate dictionaries.
- Step 2 - Create lands on worker 1. `[SAY]` Order 104223 is saved, but only in worker 1's memory.
- Step 3 - Get lands on worker 3. `[SAY]` Worker 3's dictionary is empty. "Order not found", randomly.
- Step 4 - Restart wipes everything. `[SAY]` A deploy or a crash empties every dictionary.
- Step 5 - The fix: one shared database. `[SAY]` All workers read and write one database that survives restarts. That's Class 5.

### Reference: the complete main.py at the end of class

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">This exact file was run, and every response shown in this script came from it (FastAPI 0.165, Pydantic 2.14, uvicorn 0.56). It is 180 lines in one single file. Remember that number for the wrap-up.</span>

```python=
from datetime import datetime, timezone
from enum import Enum
from uuid import uuid4

from fastapi import FastAPI, HTTPException, Query, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from pydantic import BaseModel, EmailStr, Field, field_validator
from starlette.exceptions import HTTPException as StarletteHTTPException

app = FastAPI(title="Meridian Order Service v2", version="0.1.0")

# ---------- in-memory "database" ----------
CATALOG = {"SNK-WHT-42": 4999, "TEE-BLK-M": 799, "CAP-RED": 499}
ORDERS: dict[int, dict] = {}
next_id = 104223


# ---------- models ----------
class Channel(str, Enum):
    website = "website"
    cartwave = "cartwave"
    pressshop = "pressshop"
    alpenmarkt = "alpenmarkt"


class Address(BaseModel):
    line1: str = Field(min_length=3, max_length=200)
    city: str = Field(min_length=2)
    pincode: str = Field(pattern=r"^[1-9][0-9]{5}$")


class OrderItem(BaseModel):
    sku: str
    quantity: int = Field(gt=0, le=10)


class OrderCreate(BaseModel):
    customer_email: EmailStr
    channel: Channel
    items: list[OrderItem] = Field(min_length=1)
    shipping_address: Address

    @field_validator("items")
    @classmethod
    def no_duplicate_skus(cls, items):
        skus = [i.sku for i in items]
        if len(skus) != len(set(skus)):
            raise ValueError("same SKU appears twice; send one line with a higher quantity")
        return items


class AddressUpdate(BaseModel):
    shipping_address: Address


class OrderOut(BaseModel):
    order_id: int
    status: str
    channel: Channel
    customer_email: EmailStr
    items: list[OrderItem]
    shipping_address: Address
    total: int
    created_at: datetime


# ---------- one error format ----------
class OrderNotFound(Exception):
    def __init__(self, order_id: int):
        self.order_id = order_id


def error_body(code: str, message: str, details=None):
    body = {"error": {"code": code, "message": message, "request_id": f"req_{uuid4().hex[:6]}"}}
    if details is not None:
        body["error"]["details"] = details
    return body


@app.exception_handler(OrderNotFound)
def order_not_found_handler(request: Request, exc: OrderNotFound):
    return JSONResponse(status_code=404, content=error_body("ORDER_NOT_FOUND", f"No order with ID {exc.order_id}"))


CODES = {404: "NOT_FOUND", 405: "METHOD_NOT_ALLOWED", 409: "CONFLICT", 422: "UNPROCESSABLE"}


@app.exception_handler(StarletteHTTPException)
def http_exception_handler(request: Request, exc: StarletteHTTPException):
    code = CODES.get(exc.status_code, "HTTP_ERROR")
    return JSONResponse(status_code=exc.status_code, content=error_body(code, str(exc.detail)))


@app.exception_handler(RequestValidationError)
def validation_handler(request: Request, exc: RequestValidationError):
    details = [{"field": ".".join(str(p) for p in e["loc"]), "problem": e["msg"]} for e in exc.errors()]
    return JSONResponse(status_code=422, content=error_body("VALIDATION_FAILED", "Request has invalid fields", details))


def get_or_404(order_id: int) -> dict:
    order = ORDERS.get(order_id)
    if order is None:
        raise OrderNotFound(order_id)
    return order


# ---------- endpoints ----------
@app.get("/")
def hello():
    return {"message": "Hello, Meridian!"}


@app.post("/v1/orders", response_model=OrderOut, status_code=201)
def create_order(order: OrderCreate):
    global next_id
    unknown = [i.sku for i in order.items if i.sku not in CATALOG]
    if unknown:
        raise HTTPException(status_code=422, detail=f"Unknown SKU: {unknown[0]}")
    total = sum(CATALOG[i.sku] * i.quantity for i in order.items)
    record = {
        "order_id": next_id,
        "status": "placed",
        **order.model_dump(),
        "total": total,
        "created_at": datetime.now(timezone.utc),
        "fraud_score": 0.12,
        "internal_note": "VIP customer, check stock manually",
    }
    ORDERS[next_id] = record
    next_id += 1
    return record


@app.get("/v1/orders", response_model=list[OrderOut])
def list_orders(
    status: str | None = None,
    channel: Channel | None = None,
    limit: int = Query(default=20, ge=1, le=100),
):
    result = list(ORDERS.values())
    if status:
        result = [o for o in result if o["status"] == status]
    if channel:
        result = [o for o in result if o["channel"] == channel]
    return result[:limit]


@app.get("/v1/orders/{order_id}", response_model=OrderOut)
def get_order(order_id: int):
    return get_or_404(order_id)


@app.get("/v1/orders/{order_id}/items", response_model=list[OrderItem])
def get_order_items(order_id: int):
    return get_or_404(order_id)["items"]


@app.patch("/v1/orders/{order_id}", response_model=OrderOut)
def update_address(order_id: int, update: AddressUpdate):
    order = get_or_404(order_id)
    if order["status"] != "placed":
        raise HTTPException(status_code=409, detail="Address can be changed only while the order is placed")
    order["shipping_address"] = update.shipping_address.model_dump()
    return order


@app.post("/v1/orders/{order_id}/cancel", response_model=OrderOut)
def cancel_order(order_id: int):
    order = get_or_404(order_id)
    if order["status"] == "shipped":
        raise HTTPException(status_code=409, detail="Order already shipped; cannot cancel")
    order["status"] = "cancelled"
    return order


@app.delete("/v1/orders/{order_id}", status_code=204)
def delete_order(order_id: int):
    get_or_404(order_id)
    del ORDERS[order_id]
```

---
title: Part 10 Wrap up and the bridge to Class 3
description: Summary, glossary of terms defined today, homework, and bridge to Class 3
duration: 240
card_type: cue_card
---

## <span style="color: skyblue;">Part 10 - Wrap-up and the bridge to Class 3</span>

<span style="background-color: red;color: White;">Instructor Note:</span>

<span style="background-color: red;color: White;">2:26-2:30. Goal: learners leave with the summary on screen and a reason to come to Class 3. Let the bridge come out of their own answers.</span>

### Back to the five bad orders

- `[BOARD]` Put Farhan's table of five bad orders back on screen.
- <span style="background-color: red;color: White;">`[ASK]` "For each of these five orders, type what stops it now."</span>
- `[EXPECTED]` 104301: EmailStr. 104302: the Channel enum. 104303: Field(gt=0). 104304: the pincode pattern. 104305: min_length=1 on items. And the ₹1 price trick is ignored, because the price now comes from our own catalog.
- `[SAY]` Every one of them is now rejected with a 422, a clear reason, the exact field, and a request ID. In our own error format. And we didn't write 200 if-statements.

### Summary `[BOARD]`

```
1. Framework   It calls our code. It does the common jobs: routing, parsing, validation,
               converting to JSON, status codes, errors and documentation.
2. The stack   caller -> uvicorn (server program, ASGI) -> FastAPI (Starlette + Pydantic) -> our functions.
               WSGI: the waiter waits at the kitchen door. ASGI: the app may pause while waiting.
               Writing code that really pauses: Class 4.
3. Parameters  {order_id} in the path = path parameter. Not in the path = query parameter.
               No default value = required. Type hints convert and check. Fixed routes come first.
4. Pydantic    Describe the shape once. Field rules, nested models, validators.
               Lax mode converts ("2" -> 2, true -> 1). Extra fields are ignored by default.
5. Output      response_model filters, checks and documents. Separate input and output models.
               201 for create, 204 for delete. Idempotency is about server state, not the response.
6. Errors      Raise, don't return. One error format, using exception handlers.
               Write the handler for Starlette's HTTPException, so routing's 404/405 are covered too.
7. Docs        OpenAPI is the specification. Swagger UI and ReDoc display it. Free, and always up to date.
8. Memory      is not storage. Restarts wipe it, and multiple workers each have their own copy.
```

### Terms defined in this class

| **Term** | **Meaning in one line** |
| --- | --- |
| http.server: HTTPServer, BaseHTTPRequestHandler | Python's built-in tools: one opens a port and accepts requests, the other reads each request and calls our do_GET |
| Library vs framework | You call a library; a framework controls the flow and calls your code |
| Inversion of control | "Don't call us, we'll call you": the framework is in control, not your code |
| Server program vs application | The program that listens on a port and speaks HTTP / our code that decides the response |
| Specification, PEP | A written document of agreed rules that two pieces of software follow / Python's numbered documents for official standards |
| Worker | One running copy of the app inside the server program |
| WSGI / ASGI | The older / newer specification between Python server programs and apps; ASGI lets the app pause while waiting and supports long-lived connections |
| Gunicorn, uWSGI / uvicorn | WSGI server programs / an ASGI server program |
| Starlette / Pydantic | The library for web jobs inside FastAPI / the library for data jobs inside FastAPI |
| Virtual environment | A separate set of installed packages for one project |
| Decorator | A function written with @ above another function, that does something with it, e.g. registers it as a route |
| Path operation | One path plus one HTTP method, and the function that handles it |
| localhost, port, hot reload | This same computer (127.0.0.1) / a numbered door that one program listens on / automatic restart when you save a file |
| JSON | A text format for data: objects, arrays, strings, numbers, true/false, null |
| Type hint | A label like order_id: int; Python ignores it, FastAPI acts on it |
| Path / query parameter | Which one resource (/orders/104223) / how to fetch a list (?channel=cartwave) |
| Enum | A type with a fixed list of allowed values |
| Schema, validation | The shape data must have / checking data against that shape |
| Pydantic model, nested model | A class that is the schema / a model used as a field inside another model |
| Parsing / serialization | JSON text to a checked Python object / a Python object to JSON text |
| Regular expression (regex) | A small language for describing the shape of text, like a 6-digit pincode |
| Coercion; lax vs strict mode | Converting input to the declared type; Pydantic's default allows it, strict mode doesn't |
| Validator | Our own checking function attached to a model (@field_validator, @model_validator) |
| Response model | The schema of what an endpoint sends back; it filters, checks and documents |
| Exception, exception handler | A signal that something went wrong / one central function that turns it into a response |
| 405 Method Not Allowed | The path exists, but not with this method |
| OpenAPI, Swagger UI, ReDoc | The API description file / an interactive page for it / a read-only page for it |
| YAML, client library | A text format like JSON that uses indentation / ready-made code that knows how to call an API |
| CRUD | Create, Read, Update, Delete |
| In-memory store | Data kept in a program variable; lost on restart, not shared between workers |
| Middleware, staging (one-line intro only) | Code that runs on every request before and after the endpoint (Class 4) / a full copy of production for final testing |

### Homework

1. Build `POST /v1/customers` and `GET /v1/customers/{customer_id}`. Use a CustomerCreate input model (name, EmailStr, and a 10-digit Indian mobile number checked with a pattern) and a CustomerOut output model. Every error must come out in our `{"error": ...}` format.
2. Add `GET /v1/orders/stats`, which returns the number of orders in each status. Place it correctly so it doesn't fall into the route order trap. Then check that `GET /v1/orders/104223` still works.
3. Alpenmarkt's CSV rows will send quantity as text, like "3". Meridian's website sends real numbers. Decide lax or strict for each, and write three lines explaining your choice, the way you'd explain it to Divya Nair (Head of Channels).
4. FDE practice: Cartwave's developer asks how to read Meridian's errors. Write your Slack reply in under 100 words, with one example error and a pointer to the /docs page.

### The bridge to Class 3

- <span style="background-color: red;color: White;">`[ASK]` "Our main.py is already 180 lines. The homework adds customers. Then products. Then Cartwave's webhook, PayFlow's webhook, and the code to call ShipFast. How long will this one file become?"</span>
  - `[EXPECTED]` Thousands of lines.
- <span style="background-color: red;color: White;">`[ASK]` "Now imagine three engineers at Meridian editing this same file on the same day. What happens?"</span>
  - `[EXPECTED]` Conflicts. Nobody can find anything.
- <span style="background-color: red;color: White;">`[ASK]` "And tomorrow we need ShipFast's secret API key to call their API. Where would you put it right now?"</span>
  - `[EXPECTED]` In main.py. Then someone says: "and then it goes to GitHub with the code".
- `[SAY]` Exactly. Today we built a service that works. In the next class, we make it ready to grow. We'll split it into separate files and layers, so every piece of code has one clear home. We'll share common things like "get the order or return 404" properly, using dependency injection, which means FastAPI hands each endpoint the things it needs, instead of every endpoint building them itself. And we'll move settings and secrets out of the code, with different settings for development, staging and production. This is how a real client codebase looks on the first day an FDE walks in.
- <span style="background-color: red;color: White;">`[ASK]` "Any questions before we close?"</span>