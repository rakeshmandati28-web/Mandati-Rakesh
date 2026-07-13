# Mandati-Rakesh
for this page creating vlogs on daily vlogs , travel vlogs &amp; content videos
Your example is a good starting point. Here's a more modern, responsive profile page with additional sections like a cover banner, profile statistics, an About section, and action buttons—all in a single HTML file.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>User Profile</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#eef2f7;
}

.container{
    max-width:900px;
    margin:40px auto;
    background:#fff;
    border-radius:15px;
    overflow:hidden;
    box-shadow:0 8px 25px rgba(0,0,0,.15);
}

.cover{
    height:220px;
    background:linear-gradient(135deg,#0d6efd,#00c6ff);
}

.profile{
    text-align:center;
    margin-top:-70px;
    padding:20px;
}

.profile img{
    width:140px;
    height:140px;
    border-radius:50%;
    border:5px solid #fff;
    object-fit:cover;
}

.profile h2{
    margin-top:15px;
}

.profile h4{
    color:#666;
    font-weight:normal;
    margin:8px 0;
}

.stats{
    display:flex;
    justify-content:center;
    gap:40px;
    margin:25px 0;
}

.stat{
    text-align:center;
}

.stat h3{
    color:#0d6efd;
}

.about{
    padding:0 40px 30px;
}

.about h3{
    margin-bottom:10px;
}

.about p{
    color:#555;
    line-height:1.7;
}

.buttons{
    margin-top:25px;
    text-align:center;
}

button{
    padding:12px 24px;
    margin:8px;
    border:none;
    border-radius:8px;
    cursor:pointer;
    font-size:16px;
}

.follow{
    background:#0d6efd;
    color:white;
}

.message{
    background:#f1f1f1;
}

button:hover{
    opacity:.9;
}

@media(max-width:600px){
    .stats{
        flex-direction:column;
        gap:15px;
    }

    .about{
        padding:20px;
    }
}
</style>

</head>

<body>

<div class="container">

    <div class="cover"></div>

    <div class="profile">

        <img src="https://via.placeholder.com/150" alt="Profile">

        <h2>John Doe</h2>

        <h4>Frontend Developer</h4>

        <div class="stats">

            <div class="stat">
                <h3>245</h3>
                <p>Posts</p>
            </div>

            <div class="stat">
                <h3>18K</h3>
                <p>Followers</p>
            </div>

            <div class="stat">
                <h3>520</h3>
                <p>Following</p>
            </div>

        </div>

        <div class="buttons">
            <button class="follow">Follow</button>
            <button class="message">Message</button>
        </div>

    </div>

    <div class="about">
        <h3>About</h3>

        <p>
            Passionate frontend developer who enjoys creating modern,
            responsive, and user-friendly web applications using HTML,
            CSS, JavaScript, and React. Always learning new technologies
            and building creative projects.
        </p>
    </div>

</div>

</body>
</html>
```

### Features

* ✅ Responsive layout
* ✅ Cover banner
* ✅ Circular profile picture
* ✅ User name and profession
* ✅ Posts, Followers, Following counters
* ✅ Follow and Message buttons
* ✅ About section
* ✅ Modern card design with shadows and rounded corners

If you're using **React**, **Next.js**, **Tailwind CSS**, or **Bootstrap**, I can also provide this profile page in those frameworks.
