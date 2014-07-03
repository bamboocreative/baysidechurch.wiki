1. [Volunteer Page](#volunteer-page)
2. [Volunteer Form](#volunteer-form)

----

There are 3 factors that go into the volunteer functionality on the new site.
* Volunteer Page
* Volunteer Form Page
* Volunteer Gravity Form

You'll need all 3. In the staging server case, the _Volunteer Page_ is titled **Volunteer**. The _Volunteer Form Page_ is called **Volunteer Form**. The _Volunteer Gravity Form_ is titled **Volunteer Form**

--

### Volunteer Page
This is a page template you should choose on the right hand sidebar of any page editor. You can then start adding fields for all of the volunteer content. 

Note: The Call to actions should be linked under the Volunteer module content editor. The URL should be:
```
http:////campus.domain.com/volunteer-form-page/?parameter-name=value
```
This URL will dynamically populate the `parameter-name` field with `value`. More about this below.


--

### Volunteer Form
This form should be added or edited through the Gravity Forms _Forms_.

Note: The _Volunteer Form Page_ should just be a standard page that hosts the _Volunteer Gravity Form_ as a shortcode. 

We want **dynamic field population** for the volunteer form, so we do that through the URL bar. Gravity forms has an advanced setting in each field where you can enable dynamic population and select a parameter name. If I have a checkbox field and the value for _Upcoming Events_ = **true**, and my checkbox field _dynamic parameter_ = **events**, my URL should be:
```
http:////campus.domain.com/volunteer-form-page/?events=true
```
This will auto select the _Upcoming Events_ checkbox.
And works great for the staging server:
```
http://granitebay.bayside-staging.com/volunteer-form/?events=true
```
Note: Each field should have a separate parameter name. 

Note: The value can be seen by selecting **show values** while editing a textbox field.