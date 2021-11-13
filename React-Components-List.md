1. AllBusiness - displays all the businesses. Used on the explore page. 
2. AllMaps - component use to generate a Google map with multiple markers by using the array method .map(). The data used for the array comes from the data folder which is located /frontend/src/data. 
3. AllReviews - displays all the reviews associated with one business
4. CreateBusiness - form to create a business
5. EditBusinessForm - form to edit a business
6. HitError - component used on any 404 page to display a photo banner with a '404 header'. This component also renders AllMapContainer and passes in a prop that ultimately displays a Google Map with markers that says "you hit a 404."
7. HomePage - used for the home page. 
8. LoginFormPage - form to login 
9. Maps - component used to generate a Google map with only ONE marker for a single business. This component is used on every single business page. 
10. Navigation - navigation bar 
11. OneBusinessTile - On the explore page, each picture is a nav link that is rendered by this component. The AllBusiness components maps out an array of businesses and displays them by using the OneBusinessTile component. 
12. PicBanner - Used to create a picture banner. This component is used in the CreateBusiness component. 
13. SignUpFormPage - form used to sign up for an account 
14. Component for a single business page 
