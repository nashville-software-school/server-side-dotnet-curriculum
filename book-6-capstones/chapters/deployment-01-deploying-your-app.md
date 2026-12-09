# ⛅️ Deployment

## Deploying Your Application

Your capstone works. You can log in, click through every view and show it off, as long as it's running on your laptop. So what happens when you want to send someone a link? Right now there's nothing for that link to point to, because the only computer running your app is the one in front of you, and it stops serving the moment you close the lid. Getting your app onto a computer that never sleeps, with an address anyone can type into a browser, is what we call `deployment`.

This exercise won't walk you through every click on one particular hosting site. Hosting platforms redesign their dashboards, change their prices and retire their free plans often enough that step-by-step instructions go stale within a year, and the platform's own documentation will always be more current than anything we could write here. Instead, you'll learn what every deployment needs, the one problem that's specific to the apps you built in this course, and where to look for good documentation once you've picked a platform.

## What Deployment Actually Is

Think about the difference between cooking dinner at home and running a restaurant. At home, you cook when you're hungry, the kitchen is set up exactly how you like it and nobody else ever sees the mess. A restaurant has to be open when customers show up, whether the chef feels like cooking or not, the ingredients have to be stocked and stored safely, and there has to be a front door with an address on it so people can find the place. It's the same food, but serving it to the public takes a whole set of things your home kitchen never needed.

Your app is in the same position. When you run `dotnet run` and `npm run dev`, your laptop is the home kitchen. The API runs only while that terminal is open, the database lives on your machine, Vite serves your React code straight from the source files and your connection string sits in user secrets that exist only on your computer. Deployment means setting up all of those same pieces on a computer somewhere else, one that's always on and has a public address.

## The Pieces Every Deployment Needs

Regardless of which platform you choose, you'll need to account for each of these:

- **An always-running API** - Something has to start your .NET app, keep it running and restart it if it crashes or the server reboots.
- **A database** - Your app needs a PostgreSQL database it can reach. This can run on the same server as your API, or it can be a hosted database from a separate provider.
- **A built client** - In production, your React code isn't served by the Vite dev server. Running `npm run build` produces a folder of plain HTML, CSS and JavaScript files (Vite puts them in `dist`), and those files are what browsers download.
- **A URL with HTTPS** - Users need an address to visit. Most platforms give you a free subdomain with HTTPS already set up. A custom domain name is optional, and usually costs money.
- **Configuration and secrets** - Your connection string and your initial admin password can't come from user secrets on the server, and they should never be committed to GitHub. Platforms let you set them as `environment variables` instead, and ASP.NET reads environment variables the same way it reads `appsettings.json`.
- **Migrations** - Your production database starts out empty. Your migrations need to be applied to it before your app can use it, just like you ran `dotnet ef database update` on your own machine.

## The Login Problem You Will Run Into

This one is specific to the apps you built with cookie authentication in this course, and it's the most likely reason a deployment that looks finished still doesn't work.

When you log in, your API sends back a cookie, and every request after that includes the cookie so the API knows who you are. If you look at the cookie in the Network tab, you'll see `samesite=strict` on it. That tells the browser to only send the cookie with requests going to the same site that set it. During development, your React app runs at one address and your API runs at another, which should break this completely. It doesn't break because of the `proxy` setting you added to `vite.config.js`. Vite quietly forwards every request that starts with `/api` to your API, so as far as the browser knows, the client and the API are the same site.

That proxy only exists while `npm run dev` is running. Once you deploy, nothing is doing that job anymore unless you set something up to do it. If you put your React app on one hosting service and your API on another, the app will load, the login form will appear, and then login will quietly fail, or appear to work and then forget who you are on the next request.

So whatever you deploy needs to serve your client and your API from the same site, the way Vite's proxy did. There are two common ways to do that:

1. **Have ASP.NET serve your React files.** Your built client goes into the API project's `wwwroot` folder, and your API serves those files alongside its endpoints. This leaves you with only one app to deploy, which makes it the simplest option on most platforms. Read [Overview of Single Page Apps in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/client-side/spa/intro) and [Static files in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/static-files), and pay attention to `UseStaticFiles` and `MapFallbackToFile`.
2. **Put a reverse proxy in front of both.** A web server like `nginx` receives every request, serves your built React files itself and forwards anything starting with `/api` to your API. This is exactly what Vite's proxy was doing for you, and it's the usual approach when you're managing your own server.

## Choosing Where to Deploy

Hosting options fall into a few broad categories:

- **A virtual server** - You rent a Linux machine (DigitalOcean calls theirs a Droplet) and install everything yourself: the .NET runtime, PostgreSQL, nginx and HTTPS certificates. You get complete control and learn the most, and you're also responsible for every piece of it.
- **A platform as a service** - You give the platform your code, and it builds it, runs it, restarts it and gives you HTTPS. Render and Azure App Service both work this way. You give up some control in exchange for much less setup.
- **A hosted database** - Some providers only run databases. You can pair one with either of the options above so you don't have to manage PostgreSQL yourself.

### Free Options

Free plans change often, so check each provider's pricing page before you commit to one. As of late 2026, these are a reasonable place to start:

- **[Azure App Service](https://azure.microsoft.com/en-us/pricing/details/app-service/linux/)** - The Free (F1) plan runs .NET apps with 1 GB of memory and 60 minutes of CPU time per day, at a `*.azurewebsites.net` address with HTTPS included. Free plans can't use HTTPS on a custom domain. Start with [Deploy an ASP.NET web app](https://learn.microsoft.com/en-us/azure/app-service/quickstart-dotnetcore).
- **[Render](https://render.com/docs/free)** - Free web services shut down after 15 minutes without traffic and take about a minute to start back up on the next visit. Render doesn't run .NET directly, so you'll need to package your app with Docker. See [Docker on Render](https://render.com/docs/docker). Render's free PostgreSQL databases expire after 30 days and are deleted two weeks later unless you upgrade, so pair it with a database from somewhere else.
- **[Neon](https://neon.com/pricing)** - A hosted PostgreSQL provider with a free plan that doesn't expire and doesn't require a credit card, with 1 GB of storage per project. See [Connect an Entity Framework application to Neon](https://neon.com/docs/guides/dotnet-entity-framework).

Paid options are worth knowing about too. A small virtual server costs a few dollars a month, and you're responsible for understanding and managing any costs your deployment creates.

## Documentation You'll Need Along the Way

Whatever platform you choose, these will come up:

- [Host and deploy ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/)
- [Configuration in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/) (for environment variables)
- [Applying Migrations](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/applying)
- [Building for Production](https://vite.dev/guide/build) with Vite
- [Set-Cookie and SameSite](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie) on MDN

If you want to explore platforms beyond the free options above, see [Hosting Platforms](./resource-01-hosting-platforms.md) for more options organized by what each one hosts.

## How You'll Know It Works

1. Visit your app's URL. If you see your login view, your client is being served correctly.
1. Log in with your admin user. If login succeeds, your client is reaching your API and your API is reaching the database.
1. Refresh the page and navigate to a few different views. If you stay logged in, the cookie is working.

Expect to get stuck at least once. Deployment errors tend to be vague, and the answer usually lives in your platform's logs, so find where your platform shows them before you need them. Every developer who has shipped an app has stared at a blank page wondering where it all went wrong, and every one of them got through it by reading the logs and the docs. You can too!

This is the end of Deployment. Head back to the [book 6 table of contents](../README.md) to see what's next.
