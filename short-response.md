# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1:

Why is it unsafe to make requests to a third-party API (like Giphy) directly from frontend JavaScript code? What specific risk does this create, and how can a malicious user exploit it?

**Your answer here**:

It is unsafe to make requests to a third-party API directly from frontend JavaScript code because it exposes your API key to anyone that inspects the page. A malicious user can exploit it by copying your API key and using it as if they were you which can cause many issues. For example, some APIs charge you per request that you make with your API key meaning someone with your key can make a lot of requests without worrying about the cost, which could end up being thousands of dollars.

## Question 2:

What is the proxy server strategy? How does it help avoid exposing API Keys in client-side code while still providing access to APIs that require keys?

**Your answer here**:

The proxy server strategy is when you set up your server as a middleman between the client and the API server. This avoids exposing the API keys in client-side code because the client will not contain the API key and instead will send a request to the server with a simple endpoint. Then the server, which holds the API key, will send the request to the API server with the key and when it gets the response, the server sends it back to the client.

## Question 3:

What is an environment variable, and why do we store API keys in a .env file instead of directly in source code? What role does .gitignore play in this setup, and what could go wrong if the .env file were accidentally committed to GitHub?

**Your answer here**:

An environmental variable is a key-value pair that exists outside your source code that you only use when the application is running. It's better to store API keys in a .env file instead of directly in source code because if you publish your code on GitHub, your entire code will be available to anyone which means your API key is exposed. To keep the .env file hidden, you add it to your gitignore file and if the .env file were accidentally committed to GitHub it would mean the file is not hidden anymore and the API key will be visible to everyone. Since it is already committed, even if you undo this action the history with your API key will still be available.
