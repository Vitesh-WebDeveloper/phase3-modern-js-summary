# Phase 3 - Modern JavaScript Summary 🚀

## 1. Callbacks

* Function passed into another function
* Used for async operations

```js
function greet(name, callback) {
  callback(name);
}
```

---

## 2. Promises

* Handle async operations
* 3 states:

  * pending
  * resolved
  * rejected

```js
const promise = new Promise((resolve, reject) => {
  resolve("Success");
});
```

---

## 3. Promise Chaining

```js
fetch(url)
  .then(res => res.json())
  .then(data => console.log(data))
  .catch(err => console.log(err));
```

---

## 4. Async/Await

* Cleaner way to handle promises

```js
async function getData() {
  const res = await fetch(url);
}
```

---

## 5. Fetch API

* Used to call APIs

```js
const response = await fetch(url);
```

---

## 6. JSON

* Converts API response to JS object

```js
const data = await response.json();
```

---

## 7. response.ok

* Checks API success

```js
if (!response.ok) {
  throw new Error("API failed");
}
```

---

## 8. Try/Catch (Error Handling)

```js
try {
  // API call
} catch (err) {
  console.log(err);
}
```

---

## 9. Loading State

```js
loading.textContent = "Loading...";
```

---

## 10. Error State

```js
error.textContent = "Something went wrong";
```

---

## 11. No Result State

```js
if (data.length === 0) {
  noResults.textContent = "No data found";
}
```

---

## 12. DOM Rendering

```js
element.textContent = data.name;
```

---

## 13. Full API Flow

1. User triggers action
2. Show loading
3. Fetch API
4. Check response.ok
5. Convert to JSON
6. Handle empty data
7. Render UI
8. Handle errors
9. Stop loading

---

## Conclusion

This pattern is used in real-world frontend applications to handle APIs efficiently.


## Interview Questions

**What is a Promise?**
A Promise is an object that represents the result of an asynchronous operation. It can be pending, resolved, or rejected.

**What is async/await?**
Async/await is a cleaner way to handle promises, making asynchronous code look synchronous.

**What is fetch?**
Fetch is a browser API used to make HTTP requests and get data from servers.

**Why use try/catch?**
To handle errors in async operations and prevent app crashes.

**What is loading state?**
A UI state shown while waiting for data from an API.

**What is no result state?**
A message shown when API returns empty data.

**What is API error handling?**
Handling failures like network issues or bad responses using try/catch and response.ok.
