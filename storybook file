<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Storybook Writer</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f4efff;
  color: #29213d;
}

header {
  background: #6633cc;
  color: white;
  text-align: center;
  padding: 25px;
}

header h1 {
  margin: 0;
}

.container {
  max-width: 850px;
  margin: 25px auto;
  padding: 20px;
}

.editor {
  background: white;
  padding: 22px;
  border-radius: 15px;
  box-shadow: 0 4px 15px #0001;
}

input, textarea {
  width: 100%;
  padding: 13px;
  margin: 10px 0;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 16px;
}

textarea {
  min-height: 300px;
  resize: vertical;
}

button {
  background: #6633cc;
  color: white;
  border: none;
  padding: 13px 20px;
  border-radius: 8px;
  cursor: pointer;
  margin: 5px;
}

button:hover {
  background: #452099;
}

.story {
  background: white;
  padding: 15px;
  margin-top: 15px;
  border-radius: 10px;
  overflow-wrap: anywhere;
}

footer {
  text-align: center;
  padding: 20px;
  color: #777;
}
</style>
</head>

<body>

<header>
  <h1>📚 STORYBOOK WRITER</h1>
  <p>Write your dreams. Create your stories.</p>
</header>

<div class="container">

<div class="editor">
  <h2>Create Your Storybook</h2>

  <input id="title" placeholder="Enter your story title">

  <input id="author" placeholder="Enter author's name">

  <textarea id="content"
  placeholder="Start writing your beautiful story here..."></textarea>

  <button onclick="saveStory()">Save Story</button>
  <button onclick="clearEditor()">New Story</button>

  <h2>My Storybooks</h2>
  <div id="stories"></div>
</div>

</div>

<footer>
  <p>© 2026 Storybook Writer. All rights reserved.</p>
</footer>

<script>
let stories = JSON.parse(
  localStorage.getItem("myStories") || "[]"
);

function displayStories() {
  const area = document.getElementById("stories");
  area.innerHTML = "";

  stories.forEach((story, index) => {
    const div = document.createElement("div");
    div.className = "story";

    const heading = document.createElement("h3");
    heading.textContent = story.title;

    const author = document.createElement("p");
    author.textContent = "Written by " + story.author;

    const read = document.createElement("button");
    read.textContent = "Read Story";
    read.onclick = () => {
      document.getElementById("title").value = story.title;
      document.getElementById("author").value = story.author;
      document.getElementById("content").value = story.content;
    };

    const edit = document.createElement("button");
    edit.textContent = "Delete";
    edit.onclick = () => {
      if (confirm("Delete this story?")) {
        stories.splice(index, 1);
        saveAll();
      }
    };

    div.append(heading, author, read, edit);
    area.appendChild(div);
  });
}

function saveStory() {
  const title = document.getElementById("title").value.trim();
  const author = document.getElementById("author").value.trim();
  const content = document.getElementById("content").value.trim();

  if (!title || !author || !content) {
    alert("Please fill in all the boxes!");
    return;
  }

  stories.push({title, author, content});

  saveAll();
  clearEditor();

  alert("Your story has been saved!");
}

function saveAll() {
  localStorage.setItem("myStories", JSON.stringify(stories));
  displayStories();
}

function clearEditor() {
  document.getElementById("title").value = "";
  document.getElementById("author").value = "";
  document.getElementById("content").value = "";
}

displayStories();
</script>

</body>
</html>
