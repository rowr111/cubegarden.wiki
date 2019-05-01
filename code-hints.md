If you want to print to the console, you do it like this:
* chprintf(stream, "%f\n\r", floating_point_number);
* chprintf(stream, "%d\n\r", decimal_number);
* chprintf(stream, "%s\n\r", string_thing);


## paging from badges
There is a command line option to let you simulate a page - type 'page'

When you page, it raises a radio_page event, which is handled by method handle_radio_page in orchard-app.c

handle_radio_page:
* sets the effect to be used during paging (it uses the name of the effect, not the method name)
* calls radioPagePopup in paging.c
  * this used to do some UI stuff but it doesn't any more now that the UI is gone
  * it sleeps for PAGE_DISPLAY_MS, which is currently set to 3500ms.  During this time the page effect will be running.
* sets everything back to the previous lighting effect.
