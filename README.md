# This is my repositiry

## My name is 3600 elo bog

![my photo](https://i.pinimg.com/736x/1a/45/e9/1a45e9ff66162d837eeb8bb76fdf0826.jpg)

**I`m JavaScript Developer.** *There is Example of my code:*
```JavaScript
const res = await fetch(
  "https://generativelanguage.googleapis.com/v1beta/models/gemini-3.8-flash:generateContent",
  {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      contents: [{ parts: [{ text: "Tell about me" }] }],
    }),
  }
);

const data = await res.json();
console.log(data.candidates[0].content.parts[0].text);
```
This is Unordered List:
* [My Discord](discord.com)
* [My Telegram]()
