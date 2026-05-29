const express = require("express");
const app = express();

const PORT = 3000;

app.get("/", (req, res) => {
  res.send("Hello Express server 🚀");
});

app.get("/api", (req, res) => {
  res.json({ message: "API working fine" });
});

app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});
