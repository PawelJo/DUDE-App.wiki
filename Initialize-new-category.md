### Create new Entry in Rules table with category and ruleText, like this:
  
 insert into Rules 
(category, ruleText) values ( 'Toiletten', '- Niemals die Runden öffentlichen Klos nehmen, immer eckig - Bring Taschentücher mit - Wenn Gastro, dann immer 50 Cent anbieten und schnell durch, meist ist dann gratis');

Please note: 
The ruleText is split by a double space. Start your first rule with a hyphen and initiate your second rule with a double space and a hyphen.

In /pages/categoryPages clone an existing categoryPage (like Doener.jsx) into a new jsx file, like Toiletten.jsx. Change function name, slug and h1.

### Create Route and Navlink

For Route:

Go to App.jsx and in const router clone an existing route and change path and element to a new path and your Toiletten.jsx.
The order doesn't matter here, since it's just the routing, not the UI.
Import your new jsx, if it doesn't auto-import.

For Navlink

Go to Homepage.jsx and clone an existing Navlink and change path and text. 
Order matters here.

### Initialize first Vendor

The app currently (as of 29.02.2024) doesn't safeguard against an empty VendorList, so your /toiletten won't work, until you create a first toilet. 

It's considered best practise to do this via the /suggest page. For this we first need to add the new category to the suggest form. 

Go to Suggest.jsx and navigate to the <CategorySelect /> component. In the values it passes add your new category (beware, you must write it exactly the same way, as it is in DB and in your Toiletten.jsx slug)

Now go to the suggest page and submit your first vendor.

That's it, congrats, share it with the homies.