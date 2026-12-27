# Express Middleware
What it is: a function that runs between the request and the response.
Why it's used: logging, reading form data, auth checks.

```js
app.use((req, res, next) => {
  console.log(req.method, req.path);
  next(); // pass to the next step
});
```

Remember: without next() or a response, the request hangs.