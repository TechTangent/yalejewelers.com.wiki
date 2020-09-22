# How to update the banner

1. Go to the [banner file](https://github.com/TechTangent/yalejewelers.com/blob/master/_includes/banner.html)
2. Click the pencil icon in the top right to edit the file
3. Edit just the text in between the `<div>EDIT HERE</div>`. New lines are ignored but if you want one, type `<br/>`.
4. Once done, scroll to bottom of page and optionally write a message about the change like "Updated for Valentine's day sale" then Submit.
5. Now to enable the banner, go to the [base layout](https://github.com/TechTangent/yalejewelers.com/blob/master/_layouts/base.html#L9-L10)
6. Click the pencil icon in the top right to edit the file
7. Change the line `<!-- {% include banner.html %} -->` to `{% include banner.html %}`
8. Save file as in step 4.

Your changes should show up within a minute or so.

## To turn off the banner

Repeat steps 5-8 but with 7 in reverse.  