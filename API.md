```
test("echoes request data", async ({request}) => {
  const data = {name: "Shin chan", job: "lifetime president"};
  const response = await request.put("https://httpbin.org/put", {data});
  const responseBody = await response.json();
  await expect(response.status()).toBe(200);
  await expect(responseBody.json).toEqual(data);
});
```

```
test("echoes request data", async ({request}) => {
  const data = {name: "Shin chan", job: "lifetime president"};
  const response = await request.put("https://httpbin.org/put", {data});
  const responseBody = (await response.body()).toString();
});
```