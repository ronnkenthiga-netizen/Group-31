<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>STUDENT_31 – AI Club</title>
</head>
<body>

<header>
  <h1>STUDENT_31</h1>
  <p>A student club for learning and understanding AI</p>
  <nav>
    <a href="#articles">Articles</a> |
    <a href="#authors">Authors</a> |
    <a href="#members">Members</a> |
    <a href="#comments">Comments</a> |
    <a href="#join">Join</a>
  </nav>
</header>

<main>
  <section>
    <h2>About us</h2>
    <p>We are students learning how AI works and how to use it responsibly. We hold weekly workshops, work on projects and write articles. No experience needed.</p>
  </section>

  <section id="articles">
    <h2>Articles</h2>
    <article>
      <h3>What is machine learning?</h3>
      <p><small>By Hillary Gathaiya· 12 Nov 2026</small></p>
      <p>Machine learning finds patterns in examples instead of using hand-written rules.</p>
      <a href="#">Read more</a>
    </article>
    <article>
      <h3>How chatbots predict the next word</h3>
      <p><small>By Alphonsos Weru · 5 Nov 2026</small></p>
      <p>Language models read text and guess what comes next.</p>
      <a href="#">Read more</a>
    </article>
    <article>
      <h3>Bias in AI</h3>
      <p><small>By Thiga Ronnken· 28 Oct 2026</small></p>
      <p>If training data leaves people out, the results will too.</p>
      <a href="#">Read more</a>
    </article>
  </section>

  <section id="authors">
    <h2>Authors</h2>
    <table border="1" cellpadding="6">
      <tr><th>Author</th><th>Course</th><th>Focus</th><th>Articles</th></tr>
      <tr><td>Hillary Gathaiya</td><td>Computer Science</td><td>Machine learning</td><td>2</td></tr>
      <tr><td>Alphonsos weru</td><td>Software Engineering</td><td>Language models</td><td>1</td></tr>
      <tr><td>Thiga Ronnken</td><td>Data Science</td><td>AI ethics</td><td>1</td></tr>
    </table>
  </section>

  <section id="members">
    <h2>Members</h2>
    <ul>
      <li>Thiga Ronnken – President</li>
      <li>Hillary Gathaiya – Vice President</li>
      <li>Alphonsos Weru – Head of Content</li>
    </ul>
  </section>

  <section id="comments">
    <h2>Comments</h2>
    <p><strong>Janet M.:</strong> The spam filter example made this click for me.</p>
    <p><strong>Kevin O.:</strong> Could we run a workshop on AI bias?</p>
    <form>
      <p><input type="text" placeholder="Your name" required></p>
      <p><textarea placeholder="Your comment" rows="4" cols="40" required></textarea></p>
      <button type="submit">Post comment</button>
    </form>
  </section>

  <section id="join">
    <h2>Join the club</h2>
    <form>
      <p><input type="text" placeholder="Full name" required></p>
      <p><input type="email" placeholder="Student email" required></p>
      <p><input type="text" placeholder="Course and year" required></p>
      <p>
        <select>
          <option>Beginner</option>
          <option>Some experience</option>
          <option>Advanced</option>
        </select>
      </p>
      <button type="submit">Send application</button>
    </form>
  </section>
</main>

<footer>
  <hr>
  <p>&copy; 2026 STUDENT_31 · Thursdays, 5 PM, Room 31</p>
</footer>

</body>
</html>