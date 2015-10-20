## Adding social media images to your park pages

The power of [CaliParks.org](http://CaliParks.org) lies in the hundreds of thousands of of images we've harvested from social media within California's nearly 12,000 parks. These images tell the ongoing story of how all kinds of people use parks, from photographers taking sunset photos to parents photographing their children to couples taking selfies after climbing to the top of a summit.

With so many photos and so many parks, we couldn't possibly curate the feeds for all these parks. Luckily, in our experience since launching the site in February 2015, just a tiny fraction of images are of-topic or offensive. And when they're truly offensive, the hosting sites (Instagram and Flickr at the moment) do a surprisingly good job of nixing images in violation of their terms.

Even so, park agencies can't easily include unfiltered feeds from their parks. Some common practices, like college kids drinking beer in a picnic area, may not be the thing the park wants to highlight in particular.

Luckily there are really easy, off-the-shelf tools anyone can use to make their own curated image collections to embed on their park pages.

## Overview

Our suggested method relies on a combination of Pinterest and Instagram, and then basically boils down to four steps:

1. Make a dedicated board on Pinterest for each park you want to curate.
2. Install Pinterest's browser plug-in to make pinning really easy from anywhere on the internet
3. Find and pin images ([Caliparks.org](http://Caliparks.org) is a great place to look!)
4. Use Pinterest's widget-builder to make a nice embedded widget to include on your park page.

## Make a Pinterest board
![01-pinterest-makeboard](https://cloud.githubusercontent.com/assets/1423200/10593949/f6cf2cb0-767c-11e5-85f2-4003b0151465.png)

We'd recommend creating one master account for the agency or sub-district in larger agencies, to create and own all boards, which can later be shared with other staff (or trusted volunteers) for management (more on that below).

Make a board for each park for which you'll need an embed. It's probably a good idea to start with a test case of just a few parks to make sure the whole process will mesh well with other practices.

## Install the browser plug-in

Pinterest makes a range of simple plugins that make it ridiculously easy to pin any image you find anywhere on the web:

[![02-pinterest-installbrowserplugin](https://cloud.githubusercontent.com/assets/1423200/10593951/f6d0ec58-767c-11e5-8529-5f551846a35c.png)](https://help.pinterest.com/en/articles/add-pinterest-browser-button#Web)

[Add the button for whichever browser you like to use.](https://help.pinterest.com/en/articles/add-pinterest-browser-button#Web)

## Find and pin images

Next, you have to find some images. You probably want about a dozen per park to start. Keep in mind that things you pin might get removed by the image owners (like someone makes their account private, deletes an image, etc.), so you want enough to start with that a few might get deleted and it won't be a problem.

[CaliParks](http://Caliparks.org) is a great place to look for images! (Just be sure to click through to Instagram or Flickr and pin from the source page for each photo, vs. the overall park page on CaliParks.)

![03-findphotos](https://cloud.githubusercontent.com/assets/1423200/10593953/f6d1fb48-767c-11e5-8489-0be379f810ad.png)

But you can also find images on directly on Flickr or Instagram and of course you can pin images on any other website as well. This approach is very agnostic about sources: If your cooperating organization has a great photo gallery that's maybe built with old tech, no worries. Just pin their images and you'll be able to showcase them.

![04-pinphotos](https://cloud.githubusercontent.com/assets/1423200/10593952/f6d1a1f2-767c-11e5-905d-97b0282b619e.png)

Be sure to select the appropriate board. Once you choose a park board the first time, Pinterest remembers your choice until you select a different board, which is handy for plowing through a lot of images park by park.

## Make the widget

Now that you have a board full of images, it's time to make your widget. You have to do this only once per board. When you pin more images in the future, they'll show up automatically. Note that in many organizations, this step (building the widget) would be done by your web developers, though the basic settings are quite easy for anyone mildly technical to try out.

Pinterest provides a pretty easy, and very flexible, [widget builder](https://developers.pinterest.com/tools/widget-builder/#do_embed_board). You can experiment with different sizes and configurations until you find the one that works best with your site design.

Here are some of the settings we used in our example for Mount Diablo State Park (linked below):
![05-buildwidget](https://cloud.githubusercontent.com/assets/1423200/10593950/f6cf3e8a-767c-11e5-9bca-aebd12da0fac.png)

Once the widget is looking good, grab the embed code and place it in your page or template:

(We have some notes at the end of this post about how this might scale in a production environment.)

## Example board in place on Mount Diablo State Park's page}

To test out the process, we did a full round trip including embedding the widget in the existing sidebar on a static version of the official page for [Mount Diablo State Park](http://danrademacher.github.io/parktest/).

[![08-embedwidget](https://cloud.githubusercontent.com/assets/1423200/10593957/f6e76c08-767c-11e5-84f9-20e76c6a4ff6.png)](http://danrademacher.github.io/parktest/)

It took less than an hour to put that together, including selecting a first batch of images.

Compare that to the "image gallery" on [the live site](http://www.parks.ca.gov/?page_id=517) (scroll down), and it seems clear that the potential benefits of using social media for this work are quite large.

[![existinggallery](https://cloud.githubusercontent.com/assets/1423200/10594304/a21b3214-7680-11e5-9e76-69f82d147386.png)](http://www.parks.ca.gov/?page_id=517)

## BONUS: share board management with front-line staff

One of the core principles we're working from here is to reuse existing tools and social media "ecosystems" as much as we can. A key reason for that is that companies like Pinterest are churning out great new features all the time.

One of those is shared management of your boards. For any given park, the front-line staff and volunteers can easily be given access to your official board to help add good images:
![09-shareboardmanagement](https://cloud.githubusercontent.com/assets/1423200/10593956/f6e6adf4-767c-11e5-9195-16af1c9bbe0e.png)

This has at least two benefits:

1. The work of finding and selecting images is distributed across more people. Many hands make light work.
2. Staff and volunteers have direct (but circumscribed) control over how their park is presented on the agency's website.

## Some notes on scaling this practice for many parks

That's all well and good for a few parks. But what about an agency like State Parks that has hundreds of units?

There's no question that curating images for 300 parks is a lot more work than doing it for 3 parks. However, with some careful organization and work in the setup, a board for every park is a manageable goal. (And, we should note, that it should be possible on any site to start with a few parks and add more as you can. Or simply leave out boards for parks where you don't want them, as perhaps for units with severely limited access.)

The key to quick rollout of a lot of boards would be:

1. Use a spreadsheet with the same IDs your website uses to identify each park, and tie that to the board URLs. That way, your web developers can easily pull out just the unique board name (like `mount-diablo-state-park`) and store that value in your Content Management System, while the overall code for assembling the embed can be stored in your site template.

2. Use that or another spreadsheet, ideally a shared Google Doc or similar, to track which boards have been made, which have images, and who is responsible for curating those boards.

[Here's an example of what a sheet like that could look like](https://docs.google.com/spreadsheets/d/17JeDSU0zph-EIFpWFl3LACoyaHL-RopLZK2aC6dzD_8/edit#gid=0).