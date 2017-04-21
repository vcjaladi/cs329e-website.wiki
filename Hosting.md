The website is hosted on DigitalOcean. We registered an account with them, created a "droplet", and then used SSH to connect to the server. We then cloned our repository on the server and used a virtual environment to run our Flask application.

Our website was previously hosted on GitHub Pages. The domain url, "bigbands.me", is a domain provided by Namecheap and used as the cover for the GitHub Pages url. To accomplish this, it was necessary to create a CNAME file in the repository that contained the text: bigbands.me . By doing so, GitHub Pages used that file and its contents to apply the custom url.

The majority of the files in the Git Repository are html files, which are the meat of the website. There is also a css file which defines the overall design/style of the website. Finally, there are image files in the images directory which are used throughout the website.

---