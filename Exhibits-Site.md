The Exhibits site will soon switch over to the Child theme and will require certain configuration and/or maintenance that will be explained on this page.

The site - currently - consists of 3 main pages, 1 of which is a static **About** page and 2 other pages which are populated by either **exhibit** or **event** _custom-post-types_ (here-on referred to as CPT/s) from the **Maihaugen Gallery** or the **Rotch Library**.

The **Home** page uses the **Exhibits | Home Page** template and is populated by any CPTs that are made sticky.

![Exhibits Home Page](https://snag.gy/kRtalE.jpg)

As seen in the screenshot below, we see the list of Exhibit CPTs and the corresponding posts above selected as sticky.

![Exhibit Posts](https://snag.gy/Z3URYd.jpg)

The Exhibits page uses the **Exhibits | Current, Upcoming & Past** template and is a feed that is automatically populated by all Exhibits CPTs according to date.

![Exhibits Page Feed](https://snag.gy/GT6Hl3.jpg)

In addition to the above page, there is also a category page each for both the **Maihaugen Gallery** and **Rotch Library** which uses an identical layout to display their respective _exhibits_. These can be accessed via the filter in the sidebar:

![Exhibits Filter](https://snag.gy/2OXCma.jpg)

This filter is set via a menu widget that is created as seen in the screenshot below:

![Adding Links to Exhibits Filter](https://cloud.githubusercontent.com/assets/1832277/17906832/f416830c-6946-11e6-8d37-4d31910ad17c.png)

And the menu widget is set as follows, where the menu that was created in the screenshot above is selected in the dropdown:

![Location Filter Widget](https://snag.gy/29NiCx.jpg)

Lastly, let's look how to create an exhibit post:

![Add Exhibit Post](https://cloud.githubusercontent.com/assets/1832277/17981824/4fd86b8c-6ad3-11e6-8e78-36f81a7a70f8.png)

Most of steps (**A**) - (**H**) above are pretty obvious and self-explanatory, but it is important to note that besides adding the title and content, steps (**A**) and (**B**); a _starting_ and _end_ date to the exhibit is also required, steps (**D**) and (**E**); an image, step (**F**), of exactly 432px x 300px is needed; and also very important is step (**H**): although _not_ required by the interface, a _category_ of either **Maihaugen Gallery** or **Rotch Library** _must_ be selected in order for the exhibit to post correctly.