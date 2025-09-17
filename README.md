<!doctype html>
<html>
<head><meta charset="utf-8"><title>Signup / Login</title></head>
<body style="font-family:Arial;padding:20px;">
  <h2>Create account</h2>
  <form id="signup">
    <input name="name" placeholder="Full name" required><br><br>
    <input name="email" type="email" placeholder="Email" required><br><br>
    <input name="password" type="password" placeholder="Password" required><br><br>
    <button>Create account</button>
  </form>

  <h2>Login</h2>
  <form id="login">
    <input name="email" type="email" placeholder="Email" required><br><br>
    <input name="password" type="password" placeholder="Password" required><br><br>
    <button>Login</button>
  </form>

  <div id="msg"></div>

  <script>
    function post(path, data){
      return fetch(path, {
        method:'POST', headers:{'Content-Type':'application/json'},
        body: JSON.stringify(data)
      }).then(r=>r.json());
    }

    document.getElementById('signup').onsubmit = async e => {
      e.preventDefault();
      const fd = Object.fromEntries(new FormData(e.target).entries());
      const res = await post('/signup', fd);
      document.getElementById('msg').innerText = res.message;
    };

    document.getElementById('login').onsubmit = async e => {
      e.preventDefault();
      const fd = Object.fromEntries(new FormData(e.target).entries());
      const res = await post('/login', fd);
      if(res.success) document.getElementById('msg').innerText = `Hello ${res.name}! Logged in.`;
      else document.getElementById('msg').innerText = res.message;
    };
  </script>
</body>
</html> New-website
