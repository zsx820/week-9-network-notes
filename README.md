# Campus Stationery
## Week 3 Review

1. Which type of vulnerability is the hardest to discover, and why?

The hardest to discover are "workflow gap" vulnerabilities, such as when a user adds an item to the cart but the page doesn't clearly indicate what to do next. Individual functions appear to work correctly, and the issue only surfaces when going through the complete user workflow. Additionally, edge cases—like submitting empty input fields or entering 0/negative quantities—are often missed because they don't occur during normal operation.

2. Why is it important to define expected outcomes before testing?

Defining expected outcomes beforehand helps avoid confirmation bias (the tendency to accept what you see as correct). If you observe the actual result first and then judge it, you might unconsciously accept a bug as normal behavior. By specifying expectations in advance, testing becomes an objective comparison, making inconsistencies immediately apparent and easier for others to reproduce and verify.

3. Which "crazy" idea did you choose for Chen Pin, and why?

I chose the "Self-service Print Reservation" idea. Since Chen Pin runs a stationery shop, students frequently need to print course materials, but the shop has a limited number of printers, leading to queues during peak hours. Allowing users to upload files and reserve a print time in advance enables them to simply pick up their documents upon arrival. This saves waiting time and effectively integrates the printing service with online orders.

## Week 4 Reflection

1. Which part of the page was the most difficult to write? How did you find and fix the errors?

The form section was the most difficult to write, especially ensuring that the `for` attribute of the `<label>` exactly matched the `id` of the `<input>`. I noticed that clicking the label didn't move the cursor into the input field. I used DevTools to inspect the elements, found a spelling mismatch, and fixed it.

2. Why is it important to use semantic tags (such as header, main, footer, nav)?

Semantic tags make the code structure clearer. They not only make the code easier for us to read and maintain, but also help assistive technologies like screen readers better understand the page content, which improves web accessibility.

3. Why must some class names and ID names be typed exactly as instructed in the lab?

Because the subsequent CSS styles and JavaScript interactions (like in Lab 6 and Lab 7) will directly use these specific IDs and class names to find and manipulate the elements. If the names don't match, the scripts won't be able to find the targets, causing the features to fail.

## Week 5 reflection

1. Which CSS idea (box model, flexbox or media query) made the biggest difference, and why?

Media queries made the biggest difference because they allowed the product grid to adapt seamlessly to different screen sizes. By adjusting the number of columns based on the viewport width, the layout became fully responsive and user-friendly on mobile devices.

2. What did DevTools show me that I couldn't see in my code?

While inspecting the Network panel, DevTools revealed that my `script.js` file was loading with a size of 0 bytes and no 200 status. This was a crucial detail I couldn't see just by reading the code in VS Code, and it immediately explained why the "Add" button had no click events attached to it.

3. One change I tried in DevTools and kept.

I used the Elements panel to temporarily move the `<script>` tag from the `<head>` section to just before the closing `</body>` tag. Once I confirmed this fixed the issue by ensuring the DOM loaded before the JavaScript executed, I applied the exact same change to my `index.html` file in VS Code.

## Week 6 Reflection

**1. In my own words, what happens between clicking Add and the total changing?**

When I click an Add button, the click event fires and my listener runs the addItem function. That function reads the item name and price from the button's data attributes, converts the price into a number, then creates a new li element and adds it to the order list so it appears on the page. Finally it adds that price to the total variable and updates the total text on screen.

**2. Describe one bug you hit (or made on purpose), the clue I saw, and the fix.**

My Clear order button did nothing when I clicked it, and the page seemed to reload every time. The clue was that the whole page flashed and the order disappeared instantly, which made me think a form was being submitted. I found the button was missing type="button", so the browser treated it as a submit button, and adding type="button" fixed it.

**3. Why did we put the Clear steps in a named function?**

Putting the steps in a function called clearOrder means I can reuse them without writing the same code twice. In Lab 7 I will need to clear the order after a successful form submission, so I can simply call clearOrder() there. It also makes the code easier to read, because the function name explains what that block of code does.

## Week 7 reflection

1. What happened in the red box with the img onerror input, and why?

In the red box, the browser ran the JavaScript and popped up an alert, while the green box just showed the tags as plain text. This happened because innerHTML parses the input as HTML, so the broken img triggered its onerror handler. textContent never parses tags, so it is safe.

2. Why do real websites check input again on the server?

Anyone can open DevTools and delete maxlength or required, or turn off JavaScript, so browser checks only stop honest mistakes. An attacker can also send data straight to the server without using the page at all. That is why real systems validate everything again on the server, which users cannot tamper with.

## Week 8 reflection

1. Describe what happens, step by step, when your phone opens your laptop's IP address and :8000.

When I type http://10.132.254.143:8000 on my phone, the phone's browser first uses the hotspot network to reach my laptop (10.132.254.143) and sends an HTTP GET request to port 8000. The Python server running on my laptop receives the request, reads index.html from the campus-shop folder and sends it back. The phone then parses the HTML, sees it needs style.css and script.js, sends two more requests, and the server returns each file with a 200 status. Finally the phone's browser assembles the three files into the page, and the JavaScript runs locally on the phone.

2. Why does http://localhost:8000 work on your laptop but not on your phone?

Because "localhost" is a special name that always points to "the device making the request" itself. On my laptop, localhost means the laptop, and the Python server is running there, so it opens. On my phone, localhost means the phone, but no web server runs on the phone, so nothing is listening on port 8000 and it can't connect. To open the site from my phone I have to use my laptop's real IP address on the hotspot network (10.132.254.143).

## Week 9 reflection

**1. List, in order, what happens between typing `https://gitee.com` and seeing the page.**

1. The browser checks its cache and the OS hosts file for `gitee.com`.
2. A DNS query is sent to resolve `gitee.com` to an IP address
   (I got 180.76.198.77).
3. The browser opens a TCP connection to that IP on port 443 using the
   three-way handshake (SYN, SYN-ACK, ACK).
4. A TLS handshake runs: the client sends Client Hello, the server
   replies with Server Hello plus its certificate, the browser verifies
   the certificate against its list of trusted CAs, and both sides agree
   on a shared session key. This is what turns the connection into HTTPS.
5. The browser sends an encrypted HTTP GET request for `/`.
6. The server sends back an encrypted HTTP response containing the HTML,
   with status 200.
7. The browser parses the HTML, then requests the CSS, JavaScript and
   images referenced in it (each of these is its own request/response
   cycle, visible in the Network tab).
8. The browser builds the DOM and CSSOM, lays out the page and paints it
   to the screen.

**2. Why did ping take only a few ms for your phone but much longer for gitee.com?**

My phone was on the same Wi-Fi network as the laptop, so the packets only
travelled a few metres through the local router. There were almost no hops
between us, which is why the round trip averaged 7 ms and the TTL came back
as 64 (barely decremented). gitee.com is a remote server, so the packets had
to pass through many routers and internet exchange points before reaching the
data centre and coming back. Each hop adds processing and queuing delay, and
the physical distance is much greater, so the round trip was longer. The TTL
of 55 confirmed this: the value had been decremented roughly nine times on
the way back, meaning about nine routers were involved.

**3. Why POST is not enough to protect a password, and what is.**

POST only changes where the password is placed, not whether it is protected.
When I switched my test form from GET to POST, the password disappeared from
the address bar, the browser history and the server log, which is an
improvement. But the DevTools Payload tab still showed
`password: Shop123` in plain text, because over plain HTTP the request body
is sent unencrypted. Anyone on the same network running a packet capture such
as Wireshark would read it exactly as easily as they read the GET version.
POST hides the password from casual onlookers, not from attackers.

What actually protects a password is HTTPS. TLS encrypts the entire HTTP
conversation, including the URL, headers and body, so a packet capture shows
only ciphertext. HTTPS also authenticates the server with a certificate, which
stops an attacker from impersonating the site and collecting credentials. On
top of that, the server should store passwords as salted hashes rather than in
plain text, so a stolen database does not hand over the real passwords.