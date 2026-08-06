Put two files in this folder:

  photo.jpg   — a square headshot (600x600px or larger works well)
  CV.pdf      — your CV

Then in index.html, find the line that says:

  <div class="portrait portrait-ph" aria-hidden="true">IS</div>

and replace it with:

  <img class="portrait" src="assets/photo.jpg" alt="Irzam Sarfraz">

The CV links (sidebar + the Download CV button) already point at
assets/CV.pdf, so those start working as soon as the file is here.
