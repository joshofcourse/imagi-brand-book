# Hosting this Brand Book

This package holds the brand book as a static website. You can host it on Cloudflare Pages, which is free. Setup takes about 5-10 minutes, following the directions below.

All you will need is a web browser, an email address, and the zip file we provided.

## 1. Create a free Cloudflare account

1. Go to https://dash.cloudflare.com/sign-up
2. Sign up with your email and verify it.

## 2. Upload the site

1. Unzip the provided package so you have the complete file folder of the package accessible. Cloudflare limits each uploaded file to 25 MB, so you must upload the folder, not the zip file.
2. In the Cloudflare dashboard, go to **Compute > Workers & Pages** in the left menu.
3. Click **Create application**, then choose **Upload your static files**.
4. Choose **Drag and drop your files** (it may be labelled "Upload assets").
5. Enter a Worker name, for example `our-brand-book`, then click **Create project**.
6. When the upload is done, click **Deploy site**.

*Your brand book will now be live! 🎉 Cloudflare will provide the public URL once the deployment finishes.*

You can stop here, or if you want to add a custom domain to this site, continue on to the next section below.

## 3. Use your own domain (optional)

1. Open your project in **Compute > Workers & Pages**.
2. Go to **Custom domains**, then **Set up a custom domain**.
3. Enter the domain, for example `brand.your-website.com`, and follow the prompts.

If your domain's DNS is not managed by Cloudflare, you need to add a CNAME record with your DNS provider. Cloudflare shows the exact value to use.

## Updating the site later

1. Open your project in **Compute > Workers & Pages**.
2. Click **Create deployment**.
3. Drag in your modified site folder and deploy.

## Other Notes

- Cloudflare's free hosting tool has some limitations: it can accept up to 1,000 files per project and a maximum of 25MB per file.
