
## Key Concepts Learned today
 
### ১. package.json এ `"start": "node index.js"`
 
এটা একটা shortcut command। এটা ছাড়া সার্ভার চালাতে হলে টার্মিনালে লিখতে হতো `node index.js`। কিন্তু script এ যোগ করার পর শুধু `npm start` লিখলেই একই কাজ হয়ে যায়। এটা টিম work এ বা deployment এর সময় খুব কাজে লাগে, কারণ সবাই একই standard command ব্যবহার করে।
 
### ২. POST method
 
```javascript
app.post("/users", (req, res) => {
  const newUser = req.body;
  newUser.id = users.length + 1;
  users.push(newUser);
  res.send(newUser);
});
```
 
GET দিয়ে শুধু data আনা যায় (read), কিন্তু POST দিয়ে client থেকে নতুন data server এ পাঠানো যায় (create)। এখানে client একটা user এর info পাঠাচ্ছে (`req.body` তে), আর server সেটা `users` array তে যোগ করে দিচ্ছে।
 
সংক্ষেপে HTTP methods:
 
| Method | কাজ |
|---|---|
| GET | Data আনা |
| POST | নতুন data তৈরি করা |
| PUT/PATCH | Data update করা |
| DELETE | Data মুছে ফেলা |
 
### ৩. .gitignore এ node_modules
 
আগেই বলেছি — `node_modules` ফোল্ডারটা অনেক ভারী (হাজার হাজার ফাইল), এবং `npm install` দিলেই আবার তৈরি হয়ে যায়। তাই এটা GitHub এ push না করে `.gitignore` তে রেখে বাদ দেওয়া হয় — repository হালকা রাখার জন্য।
 
### ৪. app.use(express.json());
 
এটা একটা middleware। এর কাজ হলো — client যখন POST request এর সাথে JSON data পাঠায় (যেমন `{name: "Karim", email: "karim@gmail.com"}`), Express স্বাভাবিকভাবে সেটা বুঝতে পারে না।
 
`express.json()` মাঝখানে দাঁড়িয়ে সেই raw JSON data কে parse করে `req.body` তে সহজে ব্যবহারযোগ্য object আকারে রূপান্তর করে দেয়। এটা না থাকলে `req.body` undefined দেখাবে।
 
## License
 
This project is open source and available for personal or educational use.
