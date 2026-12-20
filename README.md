# Book-and-Running-Key-Cipher
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Book and Running Key Cipher</title>

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f1f5f9;
    color: #172334;
    line-height: 1.6;
}

header {
    background: linear-gradient(120deg,#10233f,#176b70);
    color: white;
    text-align: center;
    padding: 45px 15px;
}

header h1 {
    font-size: 32px;
    margin-bottom: 10px;
}

header p {
    color: #d7e6ef;
}

nav {
    background: #142b4a;
    padding: 15px;
    text-align: center;
    position: sticky;
    top: 0;
    z-index: 10;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 8px;
    font-size: 14px;
    display: inline-block;
}

nav a:hover {
    color: #62e6d5;
}

.container {
    max-width: 1100px;
    margin: auto;
    padding: 20px;
}

section {
    background: white;
    padding: 25px;
    margin: 20px 0;
    border-radius: 12px;
    box-shadow: 0 3px 12px #00000012;
}

h2 {
    color: #142b4a;
    margin-bottom: 15px;
    border-bottom: 2px solid #168b89;
    padding-bottom: 8px;
}

h3 {
    color: #168b89;
    margin: 15px 0 8px;
}

p {
    margin-bottom: 12px;
}

ul, ol {
    margin-left: 25px;
}

li {
    margin-bottom: 7px;
}

textarea, input {
    width: 100%;
    padding: 12px;
    margin: 8px 0 15px;
    border: 1px solid #b9c7d5;
    border-radius: 7px;
    font-size: 15px;
}

button {
    background: #168b89;
    color: white;
    border: none;
    padding: 12px 18px;
    border-radius: 7px;
    cursor: pointer;
    margin: 5px;
    font-weight: bold;
}

button:hover {
    background: #106b69;
}

.output {
    background: #142b4a;
    color: #9ce6df;
    padding: 15px;
    margin-top: 15px;
    border-radius: 7px;
    min-height: 45px;
    overflow-wrap: anywhere;
    white-space: pre-wrap;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin: 15px 0;
}

th, td {
    border: 1px solid #ccd5df;
    padding: 10px;
    text-align: left;
}

th {
    background: #142b4a;
    color: white;
}

tr:nth-child(even) {
    background: #f1f5f9;
}

.formula {
    background: #e8f4f3;
    padding: 15px;
    border-left: 4px solid #168b89;
    margin: 12px 0;
    font-weight: bold;
}

.card {
    background: #f4f8fb;
    border: 1px solid #dce5ed;
    padding: 15px;
    margin: 12px 0;
    border-radius: 8px;
}

footer {
    background: #142b4a;
    color: white;
    text-align: center;
    padding: 25px;
    margin-top: 30px;
}

@media(max-width:600px) {
    header h1 {
        font-size: 25px;
    }

    section {
        padding: 16px;
    }

    table {
        font-size: 12px;
    }

    th, td {
        padding: 6px;
    }
}

</style>
</head>

<body>

<header>
    <h1>BOOK AND RUNNING KEY CIPHER</h1>
    <p>Information Security Project</p>
    <p>Classical Encryption Techniques</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#book">Book Cipher</a>
    <a href="#running">Running Key</a>
    <a href="#attacks">Attacks</a>
    <a href="#testing">Testing</a>
</nav>

<div class="container">

<!-- HOME -->

<section id="home">

<h2>Welcome to Our Project</h2>

<p>
This project demonstrates two classical encryption
techniques: Book Cipher and Running Key Cipher.
It provides encryption and decryption facilities
through an interactive website.
</p>

<div class="card">
<h3>Project Information</h3>

<p><b>Project Name:</b> Book and Running Key Cipher</p>

<p><b>Subject:</b> Information Security</p>

<p><b>Submitted To:</b> Madam Aneeza</p>

<p><b>Department:</b> Software Engineering</p>

<p><b>Program:</b> Data Science</p>

<p><b>Technology:</b> HTML, CSS, JavaScript</p>
</div>

<h3>Submitted By</h3>

<table>
<tr>
<th>Student Name</th>
<th>Roll Number</th>
</tr>

<tr>
<td>Hina Arshad</td>
<td>25011598-151</td>
</tr>

<tr>
<td>Alina</td>
<td>25011598-146</td>
</tr>

<tr>
<td>Tahira</td>
<td>25011598-099</td>
</tr>

<tr>
<td>Maryam</td>
<td>25011598-132</td>
</tr>

</table>

</section>

<!-- ABOUT -->

<section id="about">

<h2>1. Introduction</h2>

<p>
Cryptography is the science of protecting information
by converting readable information into an encrypted
form that unauthorized people cannot understand.
</p>

<p>
This project demonstrates two classical encryption
methods: Book Cipher and Running Key Cipher.
</p>

<h3>Objectives</h3>

<ul>
<li>Understand plaintext and ciphertext.</li>
<li>Understand encryption and decryption.</li>
<li>Implement Book Cipher.</li>
<li>Implement Running Key Cipher.</li>
<li>Understand modular arithmetic.</li>
<li>Study attacks and limitations.</li>
<li>Compare both encryption techniques.</li>
</ul>

<h3>Basic Concepts</h3>

<table>

<tr>
<th>Term</th>
<th>Meaning</th>
</tr>

<tr>
<td>Plaintext</td>
<td>Original readable message.</td>
</tr>

<tr>
<td>Ciphertext</td>
<td>Encrypted message.</td>
</tr>

<tr>
<td>Encryption</td>
<td>Converting plaintext into ciphertext.</td>
</tr>

<tr>
<td>Decryption</td>
<td>Recovering the original message.</td>
</tr>

<tr>
<td>Key</td>
<td>Secret information used for encryption.</td>
</tr>

<tr>
<td>Cipher</td>
<td>Algorithm used for encryption and decryption.</td>
</tr>

</table>

</section>

<!-- BOOK CIPHER -->

<section id="book">

<h2>2. Book Cipher</h2>

<p>
Book Cipher is a classical encryption technique
that uses an agreed reference text or book.
Each word in the message is replaced by its
position in the reference text.
</p>

<h3>How It Works</h3>

<ol>
<li>Enter reference book text.</li>
<li>Enter the message.</li>
<li>The program searches each message word.</li>
<li>It finds the position of each word.</li>
<li>The positions become encrypted output.</li>
</ol>

<h3>Book Cipher Encryption</h3>

<label>Reference Text</label>

<textarea id="bookText">the cat reads a book and the cat sleeps</textarea>

<label>Message</label>

<textarea id="bookMessage">cat reads book</textarea>

<button onclick="bookEncrypt()">Encrypt</button>

<button onclick="bookDecrypt()">Decrypt</button>

<div id="bookResult" class="output">
Encrypted or decrypted result will appear here.
</div>

<h3>Example</h3>

<p><b>Reference Text:</b> the cat reads a book and the cat sleeps</p>

<p><b>Message:</b> cat reads book</p>

<table>
<tr>
<th>Word</th>
<th>Position</th>
</tr>

<tr><td>the</td><td>1</td></tr>
<tr><td>cat</td><td>2</td></tr>
<tr><td>reads</td><td>3</td></tr>
<tr><td>a</td><td>4</td></tr>
<tr><td>book</td><td>5</td></tr>
<tr><td>and</td><td>6</td></tr>
<tr><td>the</td><td>7</td></tr>
<tr><td>cat</td><td>8</td></tr>
<tr><td>sleeps</td><td>9</td></tr>
</table>

<p class="formula">
Encrypted Output: 2 3 5
</p>

</section>

<!-- RUNNING KEY -->

<section id="running">

<h2>3. Running Key Cipher</h2>

<p>
Running Key Cipher is a polyalphabetic substitution
technique. It uses a key string to encrypt each
letter of the plaintext.
</p>

<h3>Letter Mapping</h3>

<div class="formula">
A = 0, B = 1, C = 2, ... Z = 25
</div>

<h3>Encryption Formula</h3>

<div class="formula">
C = (P + K) mod 26
</div>

<h3>Decryption Formula</h3>

<div class="formula">
P = (C - K + 26) mod 26
</div>

<h3>Running Key Encryption and Decryption</h3>

<label>Enter Message</label>

<textarea id="runningMessage">HELLO</textarea>

<label>Enter Key</label>

<input type="text" id="runningKey" value="WORLD">

<button onclick="runningEncrypt()">Encrypt</button>

<button onclick="runningDecrypt()">Decrypt</button>

<div id="runningResult" class="output">
Result will appear here.
</div>

<h3>Example 1</h3>

<p><b>Plaintext:</b> HELLO</p>

<p><b>Key:</b> WORLD</p>

<table>

<tr>
<th>Step</th>
<th>1</th>
<th>2</th>
<th>3</th>
<th>4</th>
<th>5</th>
</tr>

<tr>
<th>Plaintext</th>
<td>H</td>
<td>E</td>
<td>L</td>
<td>L</td>
<td>O</td>
</tr>

<tr>
<th>P Value</th>
<td>7</td>
<td>4</td>
<td>11</td>
<td>11</td>
<td>14</td>
</tr>

<tr>
<th>Key</th>
<td>W</td>
<td>O</td>
<td>R</td>
<td>L</td>
<td>D</td>
</tr>

<tr>
<th>K Value</th>
<td>22</td>
<td>14</td>
<td>17</td>
<td>11</td>
<td>3</td>
</tr>

<tr>
<th>Ciphertext</th>
<td>D</td>
<td>S</td>
<td>C</td>
<td>W</td>
<td>R</td>
</tr>

</table>

<p class="formula">
Encrypted Output: DSCWR
</p>

<h3>Example 2</h3>

<p>Plaintext: UOG</p>
<p>Key: KEY</p>
<p>Encrypted Output: ESE</p>

</section>

<!-- COMPARISON -->

<section>

<h2>4. Comparison of Both Ciphers</h2>

<table>

<tr>
<th>Feature</th>
<th>Book Cipher</th>
<th>Running Key Cipher</th>
</tr>

<tr>
<td>Type</td>
<td>Word replacement</td>
<td>Polyalphabetic substitution</td>
</tr>

<tr>
<td>Encryption</td>
<td>Whole words</td>
<td>Individual letters</td>
</tr>

<tr>
<td>Key</td>
<td>Reference book</td>
<td>Key string</td>
</tr>

<tr>
<td>Output</td>
<td>Numbers</td>
<td>Letters</td>
</tr>

<tr>
<td>Method</td>
<td>Word positions</td>
<td>Modular arithmetic</td>
</tr>

</table>

</section>

<!-- ATTACKS -->

<section id="attacks">

<h2>5. Attacks on the Ciphers</h2>

<div class="card">

<h3>1. Brute Force Attack</h3>

<p>
An attacker tries possible keys or reference
texts to discover the original message.
</p>

</div>

<div class="card">

<h3>2. Frequency Analysis</h3>

<p>
An attacker studies repeated letters, words
and language patterns to find clues about
the original message.
</p>

</div>

<div class="card">

<h3>3. Known Plaintext Attack</h3>

<p>
An attacker knows some original plaintext
and its corresponding ciphertext and uses
this information to analyze the cipher.
</p>

</div>

<div class="card">

<h3>4. Key Compromise</h3>

<p>
If the secret key or reference text becomes
known, the encrypted information may be
readable by an unauthorized person.
</p>

</div>

<h2>6. Countermeasures</h2>

<ul>

<li>Keep the secret key confidential.</li>

<li>Avoid predictable keys and reference texts.</li>

<li>Do not reuse key material.</li>

<li>Protect the reference text.</li>

<li>Use modern, properly tested encryption for
real-world sensitive information.</li>

</ul>

<h2>7. Limitations</h2>

<ul>

<li>Book Cipher requires the same reference text.</li>

<li>Every message word must exist in the reference text.</li>

<li>Running Key needs a sufficiently long key.</li>

<li>Natural-language keys can contain predictable patterns.</li>

<li>Both are classical educational ciphers.</li>

<li>They are not suitable for modern sensitive data.</li>

</ul>

</section>

<!-- APPLICATIONS -->

<section>

<h2>8. Real-Life Applications</h2>

<ul>

<li>Historical communication and code systems.</li>

<li>Learning classical cryptography.</li>

<li>Information Security classroom demonstrations.</li>

<li>Understanding encryption and decryption.</li>

<li>Studying the development of modern cryptography.</li>

</ul>

<p>
These exact classical methods are not recommended
for protecting current online banking, messaging
or other sensitive digital communications.
</p>

</section>

<!-- TESTING -->

<section id="testing">

<h2>9. Testing</h2>

<table>

<tr>
<th>Test</th>
<th>Input</th>
<th>Expected Output</th>
</tr>

<tr>
<td>Book Encryption</td>
<td>cat reads book</td>
<td>2 3 5</td>
</tr>

<tr>
<td>Book Decryption</td>
<td>2 3 5</td>
<td>cat reads book</td>
</tr>

<tr>
<td>Running Encryption</td>
<td>HELLO + WORLD</td>
<td>DSCWR</td>
</tr>

<tr>
<td>Running Decryption</td>
<td>DSCWR + WORLD</td>
<td>HELLO</td>
</tr>

<tr>
<td>Running Encryption</td>
<td>UOG + KEY</td>
<td>ESE</td>
</tr>

</table>

</section>

<!-- CONCLUSION -->

<section>

<h2>10. Conclusion</h2>

<p>
The Book and Running Key Cipher project
demonstrates two classical encryption methods.
The Book Cipher replaces words with numerical
positions, while the Running Key Cipher uses
modular arithmetic to encrypt individual letters.
</p>

<p>
This project provides practical knowledge of
encryption, decryption, classical cryptography,
security attacks and countermeasures.
</p>

<h3>References</h3>

<ul>
<li>Book and Running Key Cipher Project Documentation.</li>
<li>Information Security Course Notes.</li>
<li>Classical Cryptography Study Material.</li>
</ul>

</section>

</div>

<footer>

<h3>Book and Running Key Cipher</h3>

<p>Information Security Project</p>

<p>Submitted to Madam Aneeza</p>

<p>Educational Project | Data Science</p>

</footer>

<script>

// BOOK CIPHER ENCRYPTION

function bookEncrypt() {

    let reference = document
        .getElementById("bookText")
        .value.toLowerCase()
        .trim()
        .split(/\s+/);

    let message = document
        .getElementById("bookMessage")
        .value.toLowerCase()
        .trim()
        .split(/\s+/);

    if (!reference.length || !message.length) {
        document.getElementById("bookResult").innerText =
            "Please enter the reference text and message.";
        return;
    }

    let encrypted = [];

    for (let word of message) {

        let position = reference.indexOf(word);

        if (position === -1) {

            document.getElementById("bookResult").innerText =
                "Word not found in reference text: " + word;

            return;
        }

        encrypted.push(position + 1);

    }

    document.getElementById("bookResult").innerText =
        "Encrypted Output: " + encrypted.join(" ");

}


// BOOK CIPHER DECRYPTION

function bookDecrypt() {

    let reference = document
        .getElementById("bookText")
        .value.toLowerCase()
        .trim()
        .split(/\s+/);

    let positions = document
        .getElementById("bookMessage")
        .value.trim()
        .split(/[\s,]+/)
        .map(Number);

    if (!positions.length || positions.some(
        n => !Number.isInteger(n) ||
        n < 1 || n > reference.length
    )) {

        document.getElementById("bookResult").innerText =
            "Invalid positions. Enter positions from 1 to " +
            reference.length;

        return;
    }

    let decrypted = [];

    for (let position of positions) {

        decrypted.push(reference[position - 1]);

    }

    document.getElementById("bookResult").innerText =
        "Decrypted Message: " + decrypted.join(" ");

}


// RUNNING KEY ENCRYPTION

function runningEncrypt() {

    runningCipher("encrypt");

}


// RUNNING KEY DECRYPTION

function runningDecrypt() {

    runningCipher("decrypt");

}


// COMMON RUNNING KEY FUNCTION

function runningCipher(mode) {

    let message = document
        .getElementById("runningMessage")
        .value;

    let key = document
        .getElementById("runningKey")
        .value.toUpperCase()
        .replace(/[^A-Z]/g, "");

    let letters = message.match(/[A-Z]/gi) || [];

    if (letters.length === 0) {

        document.getElementById("runningResult").innerText =
            "Please enter a message containing letters.";

        return;
    }

    if (key.length < letters.length) {

        document.getElementById("runningResult").innerText =
            "Key is too short. Required alphabetic key letters: " +
            letters.length;

        return;
    }

    let result = "";
    let keyIndex = 0;

    for (let char of message) {

        if (/[A-Z]/i.test(char)) {

            let upper = char.toUpperCase();

            let P = upper.charCodeAt(0) - 65;

            let K = key.charCodeAt(keyIndex) - 65;

            let C;

            if (mode === "encrypt") {

                C = (P + K) % 26;

            } else {

                C = (P - K + 26) % 26;

            }

            let newChar = String.fromCharCode(C + 65);

            if (char === char.toLowerCase()) {
                newChar = newChar.toLowerCase();
            }

            result += newChar;

            keyIndex++;

        } else {

            result += char;

        }

    }

    if (mode === "encrypt") {

        document.getElementById("runningResult").innerText =
            "Encrypted Output: " + result;

    } else {

        document.getElementById("runningResult").innerText =
            "Decrypted Message: " + result;

    }

}

</script>

</body>
</html>
