# Getting Started with Google Analytics Reporting

Before anything else you need to setup the Google Analytics Sandbox for storing the metrics of your application. This means:
* [Create a new Google Account](https://accounts.google.com/SignUp) or make sure you're [logged in with an existing one](https://accounts.google.com/ServiceLogin#identifier);
* Go to Google Analytics Admin section and [define a new **Mobile App**](#create-the-mobile-app-on-google-analytics) under which all the metrics will be stored;
* [Wire-up the Google Analytics Reporter](https://github.com/hinteadan/Metrics.NET.GAReporting/wiki/Getting-Started#wire-up-the-reporter-in-your-app) in your application using the generated **Tracking Id**;
* [Do a smoke test](https://github.com/hinteadan/Metrics.NET.GAReporting/wiki/Getting-Started#smoke-test-the-data-reporting) using the [Real-Time](https://support.google.com/analytics/answer/1638637?hl=en#Events) feature of Google Analytics;
* Import the [Custom Reports](https://support.google.com/analytics/answer/1151300?hl=en) from the [Google Analytics Gallery](https://www.google.com/analytics/gallery/#posts/search/%3F_.term%3Dmetrics.net%20hinteadan%26_.start%3D0/) for easy metrics reading.

## Create the Mobile App on Google Analytics

In the [Google Analytics Admin Interface](https://analytics.google.com/analytics/web/#management/Settings) create _**a new Mobile App Property**_ under one of your accounts _(or create a new Account to group all your metrics from various apps)_.

If you're not familiar with this, check [this guide](https://support.google.com/analytics/answer/2614741?hl=en).

On the new property make sure you change the _**session**_ settings to _**timeout in 1 minute**_.

![Google Analytics Mobile App Session Settings](https://dmiqmq.dm2301.livefilestore.com/y3pDlwIKu3GYBPAMsf89EQQexBz99vNQlZA1TyvGQV6mLdaX73h0szeOVw_3wAIM7iihEFwP37JuodJrGzUcOj5AEz3e6f_Lk9CU6oKLDg7iXqAXNbL5vvEFcB0_xPz2ryVssIZWMTbu-cZaZjSru1oVQ/GoogleMobileAppMetricsSessionSettings.png?psid=1)

Click _**Apply**_ to save your settings and then go to _**Tracking Info -> Tracking Code**_ to see the _**Tracking ID**_ for the property.

You will need this parameter to wire-up the reporter in you application.

![Google Analytics Mobile App Tracking ID](https://dz041a.dm2301.livefilestore.com/y3p_pMivqmAjvozjFAs0VTzgd9oYGhb1YgGs86JxMGJjlrM0frY2NotV6JwIK0_tAqPckWwDJAlTy0JzMqxI3XDlCqSeirn2DO9S6lX2Wf8Wpcj089hOqc5a0zxgnYJZrN7khu3hYD071TFpEUAf9hUGA/GoogleMobileAppMetricsTrackingId.png?psid=1)

## Wire-up the reporter in your app

Before wiring it you must first reference it. Easiest way is to use [NuGet](http://www.nuget.org/). Install the [Google Analytics Reporter for Metrics.NET](https://www.nuget.org/packages/Metrics.Reporters.GoogleAnalytics) package, using the package management UI or from the package management console run:

```powershell
Install-Package Metrics.Reporters.GoogleAnalytics
```

Now go to the initialization code in your application, where the [Metrics.NET wiring](https://github.com/etishor/Metrics.NET/wiki/Getting-Started) happens and add the following configuration to the Metrics (_replacing, of course the **"UA-12345678-9"** with the Tracking ID that you previously created_):

```csharp
using Metrics.Reporters.GoogleAnalytics;

Metric.Config.WithReporting(cfg => cfg.WithGoogleAnalytics("UA-12345678-9"));
```

## Smoke Test the Data Reporting

Every metric is mapped to a [Google Analytics Event](https://developers.google.com/analytics/devguides/collection/protocol/v1/devguide#event).

So, in order to check that everything works fine, you should go to your Google Analytics Dashboard's Reporting Tab, [Real-Time -> Events section](https://analytics.google.com/analytics/web/#realtime/rt-event).

Also, make sure that you're looking at the mobile app reporting that you just set up (_in case you have multiple Analytics apps or sites_).

If all is well, you should see something like the screenshot below.
Keep in mind that, by default, the reporter runs at 10 minute intervals, so you should only see the first data coming in after 10 minutes of running your app.

![Google Analytics Reporting Smoke Test Screenshot](https://o2qbsq.dm2301.livefilestore.com/y3p2-j6umtSNioQjYSaXpgJ16jsimltlgo8uAeoCi6Ge6G5X_1YvvhmXn2iVZ1LGXwHz6FEXJUaOZ0YdpoL0BHBytRZkBz9XeE71OKQxE2VaM6f7u3u5yRqhHnaGLPdO6NiWTxIDMyH-G81GEQk6crXkA/gareportingsmoketest.png?psid=1)