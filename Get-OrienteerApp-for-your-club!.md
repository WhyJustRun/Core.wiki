# Getting your clubsite

The first step to using OrienteerApp is getting your clubsite, the web app that is specially catered to your club. We host the web app on our servers, and will initially set up your clubsite as as subdomain of orienteerapp.com. You can later change the domain name once you are happy with your clubsite and are ready to replace your existing club website.

1. Register for an OrienteerApp account if you haven't already. This account works across all clubs using OrienteerApp (GVOC, KOC, etc). If you haven't yet, you can go [here](http://gvoc.whyjustrun.ca/users/register/) to set up your account.
2. Email contact@russellporter.com and tnipen@gmail.com to get your clubsite, in the email, mention your username so we know who to give administrator access to. Also provide a URL to your club's facebook page in order to take advantage of Facebook Timeline integration.

## Custom domain

We are happy to support custom domains for clubsite. You can email tnipen@gmail.com to get that set up.

# Setting up your clubsite

Once we have your clubsite set up for you, we will email you the URL of your clubsite so you can log in and start setting the page up. 

Once you get to your site, click the Login/Register link in the navigation bar, and continue to sign in to your account.

You will now have magical, administrator access to your site.

In OrienteerApp, most editing functionality is accessible directly from the main site. If you want to add an event, you will see a button to do that on the home page and on the calendar. To edit an event, just go to the event, click Edit, then choose what part of the event you want to edit. Pretty simple. The only thing is, if you aren't seeing these buttons, make sure you are logged in to your account, because people without edit permissions won't see the edit buttons, which is a little confusing the first time!

## Admin section

Before you start adding events, it is useful to do some other administration of your club, like adding event series, and additional administrators to help you out. To do this, scroll to the bottom of any page, and click "Admin" (near the bottom right of the page). This will take you to your control panel, where you can configure various parts of the site. 

### Customize design

Go ahead and add event series and additional administrators now. To add people, they will have to already have a OrienteerApp account (this won't be a problem after your first club event when everyone will be registered already).


#### Header photo
You will also want to add a header photo for your clubsite. Go to the "Customize design" section to do this. The photo should be 1300 pixels wide, and no more than 150 pixels tall. Also try to use a very high quality photo, so you can have a 2600x300 pixel sized version of the header, for Retina display support when we add it in the future.

Also upload a high resolution logo of your club from this page (at least 1000x1000 pixels). This isn't currently used anywhere but will be soon.

#### CSS
You can also upload a custom CSS style to change the styling of your clubsite. Note that this may break at any time with updates to the web app, so don't heavily rely on it.

You can check out [Kooteney's css sheet](http://data.whyjustrun.ca/koc/style.css). The best is to use something like Firebug in Firefox (or the equivalent in Chrome) to experiment with changing the css.

### Event Series

Add any event series your club currently has also.

## Home page

Almost everyone that interacts with your club will use your home page, so it is important that it is awesome! Two thirds of the page are done for you automatically, pulling in your club's Facebook page updates, and your event calendar (which you will set up in the next section). That leaves the "Welcome" section. To edit this content, just click on "Welcome", and you will see the text magically becomes editable! You can enter information about your club here, and add photos using HTML or Markdown (note: no photo hosting is done by OrienteerApp, so you will have to link to photos hosted elsewhere, like Flickr or Facebook). Once your done, just hit Save and you will see the new content of your welcome section. The click to edit functionality doesn't work everywhere, but it does work for the welcome section on the home page, maps page, contact page, and resource pages.

## Events

Once you have that all set up, click Add Event. Enter all the relevant information about your event, and courses to allow for pre-registration. Also, add event organizers to give those people edit access to that event. This means you don't have to do that much work other than adding the event and adding event organizers. The event organizers won't be able to be added unless they have an OrienteerApp account, so if you don't see them, you will have to ask them to make an account first. Once you have added the event, click save and you will see the event page.

## Resource Pages

Resource pages are totally customizable pages where you can enter any freeform content. They are especially useful for providing information to club members or the public about general club operation. To create one, just go to the Resources section, then use the Add Page form at the bottom.

# Additional features/custom functionality

To be added.


Feel free to submit pull requests with bug fixes and improvements to our projects on Github:

* [OrienteerApp Clubsite](https://github.com/OrienteerApp/Clubsite)
* [OrienteerApp](https://github.com/OrienteerApp/OrienteerApp)