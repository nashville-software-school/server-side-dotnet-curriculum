# ⛅️ Hosting Platforms

If none of the free options in [Deploying Your Application](./deployment-01-deploying-your-app.md) fit what you're looking for, there are plenty of other platforms out there. These lists aren't recommendations, and pricing and free plans change often, so read each platform's current pricing before you sign up for anything.

## Full Stack (API and Client Together)
These platforms run your .NET app. If ASP.NET serves your React files, this is the only piece you need besides a database. Several of them deploy .NET apps from a `Dockerfile`.
- [Azure App Service](https://learn.microsoft.com/en-us/azure/app-service/)
- [Render](https://render.com/docs)
- [Fly.io](https://fly.io/docs/)
- [Railway](https://docs.railway.com/)
- [Koyeb](https://www.koyeb.com/docs)
- [Heroku](https://devcenter.heroku.com/categories/dotnet-support)
- [Google Cloud Run](https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-dotnet-service)
- [AWS Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create_deploy_NET.html)

## Client Only
These platforms host your built React files and nothing else, so your API has to live somewhere else. Because of the login problem explained in [Deploying Your Application](./deployment-01-deploying-your-app.md#the-login-problem-you-will-run-into), only use one of these if it can proxy your `/api` requests to your API, the way Vite's proxy did during development.
- [Netlify](https://docs.netlify.com/manage/routing/redirects/rewrites-proxies/) (see proxying to another service)
- [Vercel](https://vercel.com/docs/rewrites) (see external rewrites)

## Database Only
These providers run a hosted PostgreSQL database that your API connects to with a connection string.
- [Neon](https://neon.com/docs/introduction)
- [Supabase](https://supabase.com/docs/guides/database/overview)
- [Aiven](https://aiven.io/docs/products/postgresql)
- [Render PostgreSQL](https://render.com/docs/postgresql)
- [Azure Database for PostgreSQL](https://learn.microsoft.com/en-us/azure/postgresql/)

## Virtual Servers (Everything Yourself)
These give you a Linux machine to set up however you want: the .NET runtime, PostgreSQL, nginx and HTTPS certificates are all up to you.
- [DigitalOcean Droplets](https://docs.digitalocean.com/products/droplets/)
- [Vultr](https://docs.vultr.com/)
- [Hetzner Cloud](https://docs.hetzner.com/cloud/)
- [AWS Lightsail](https://docs.aws.amazon.com/lightsail/)
- [Oracle Cloud Free Tier](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier.htm)
