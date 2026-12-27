# Express Middleware - Lecture 16
What it is: a function that runs between the request and the response.
Why it's used: logging, reading form data, auth checks.

Remember: without next() or a response, the request hangs.

code:

```js
const express = require("express");
const users = require("./MOCK_DATA.json");
const fs = require("fs");

const app = express();
app.set("json spaces", 2);
const PORT = 8000;

//Middleware - Plugin
app.use(express.urlencoded({ extended: false }));

app.use((req, res, next) => {
    fs.appendFile('log.txt', `\n${Date.now()}: ${req.method}: ${req.path}`, (err, data) => {
        next();
    });
});

app.use((req, res, next) => {
    console.log("Hello from middleware 1");
    req.myUserName = "piyushgarg.dev";
    next();
});

app.use((req, res, next) => {
    console.log("Hello from middleware 2", req.myUserName);
    next();
});

//Routes
app.get("/users", (req, res) => {
    const html = `
    <ul>
        ${users.map((users) => `<li>${users.first_name}</li>`).join("")}
    </ul>
    `;
    res.send(html)
})

//REST API
app.get("/api/users", (req, res) => {
    return res.json(users);
})

app
    .route("/api/users/:id")
    .get((req, res) => {
        const id = Number(req.params.id);
        const user = users.find((user) => user.id === id);
        return res.json(user);
    })
    .patch((req, res) => {
        return res.json({ status: "pending" })
    })
    .delete((req, res) => {
        return res.json({ status: "pending" })
    })

app.post("/api/users", (req, res) => {
    const body = req.body;
    users.push({ ...body, id: users.length + 1 });
    fs.writeFile("./MOCK_DATA.json", JSON.stringify(users), (err, data) => {
        return res.json({ status: "success", id: users.length });
    })
})

app.listen(PORT, () => console.log(`Server started at PORT: ${PORT}`))
```