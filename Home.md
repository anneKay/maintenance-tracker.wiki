Converting from our static SEO guides pages from React to Static Pages

Why we converted SEO guides pages 
Our SEO guide pages are pages that have (`business-loans/guides/*`) path
Our Search Engine Optimization(SEO) pages google rankings were dropping because of page performance. These pages were been rendered with React components which increased the load time of the pages, to increase the page load time, we converted the pages to be rendered via embedded erb templates.

Creating a static page
1. Add a route for this endpoint if one doesn't exist already
In `config/routes/content_routes.rb` or any other route file as applicable add the endpoint

If the feature is to put behind a feature flag, do;

``` 
 if Feature.enabled? :feature_flag_name
   get "/path", to: "controller#index"
 end
```
 else, do: 

``` 
  get "/path", to: "controller#index"
```
2. Create the controller file for the route and the action.
There is an existing file, `layout/static.html.erb` which renders the header and footer for statically rendered pages. Add this in the controller class created for this file by adding `layout 'static'` inside the created controller class. This would render the header and footer on this page.

3. Create a `app/views/{controller-name}/index.html.erb` file to render html contents of the page

4. 
