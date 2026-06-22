# Vercel Deployment Notes

This package already includes the required `app` directory, so it fixes the common Vercel error:

> Couldn't find any `pages` or `app` directory.

## Steps

1. Create a GitHub repository, for example `winswift-website`.
2. Upload all files in this folder to the root of that repository.
3. In Vercel, click **Add New Project** and import the repository.
4. Keep the framework as **Next.js**.
5. Use:
   - Install Command: `npm install`
   - Build Command: `npm run build`
   - Output Directory: default / empty
6. Deploy.

## Domain / GEO Checklist

After deployment:

- Connect your final domain.
- Update sitemap and robots domain if needed.
- Add the domain to Google Search Console.
- Submit `https://yourdomain.com/sitemap.xml`.
- Test `https://yourdomain.com/robots.txt`.
- Check that important pages are indexable.
