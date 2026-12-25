
<template>
  <nav class="navbar">
    <h2>Vue Basics Lab</h2>

    <ul>
      <li><a href="#home">Home</a></li>
      <li><a href="#calculation">Calculation</a></li>
      <li><a href="#posts">Posts</a></li>
    </ul>
  </nav>
</template>

<style scoped>
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 30px;
  background-color: #42b883;
  color: white;
}

.navbar ul {
  display: flex;
  gap: 20px;
  list-style: none;
  margin: 0;
  padding: 0;
}

.navbar a {
  color: white;
  text-decoration: none;
}

.navbar a:hover {
  text-decoration: underline;
}
</style>
