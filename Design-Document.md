# Nomz
[1-2 sentence description of the app]
Nomz is your tinder for food. Food titles are great, but pictures are even better and more delicious. Nomz creates a list of pictures from local restaurants for you to swipe on, and creates a secondary lists of the restaurants associated with the pictures.

## Audience
[Who cares/uses it? why?]
This app is for anybody who is looking for new restaurants to try out within their area. 
​
## Experience
A user opens the app... [complete this thought]
User will open the app and swipe left(yes), and right(no) on pictures of food. Users can then visit the restaurants they swiped yes on.
​
# Technical
## Models
[What data are we dealing with? What classes will we create for that data?]
* Food Core Data Model
* * restaurantName: String
* * foodImage: UIImage
* * restaurantLocation: String

## Views
Swipe Left and Right Implementation
* FoodTableViewCell subclass of UITableViewCell to display food image and restaurant details ​
​
## Controllers
[What controllers will we need? What will they do?]

* UITabBarController house the two table view controllers
* FoodFilterViewController lets you input radius
* SwipeFoodViewController display images of food from nearby restaurants
* FoodWishListTableViewController display list of saved food pictures and associated restaurants in user wish list
* DetailedRestaurantViewController display restaurant details such as name, poster image, etc. User can add/remove movie from food wish list.
​
## Other
* NetworkingLayer AlamoFire to interface with yelp API and convert data into models
* PersistenceLayer use Core Data to store/delete restaurants
* ImageLayer download and cache url images using Kingfisher ​
​
# Weekly Milestone
## Week 4 - Usable Build
* Set up Storyboard
* * UITabBarController
* * Two View Controllers
* Layout MovieTableViewCell
* Implement Food model
* Implement NetworkingLayer
* Implement FoodFilterViewController
* Implement SwipeFoodViewController
* Implement FoodWishListTableViewController
* Implement DetailedRestaurantViewController

## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
* Implement PersistenceLayer
* Implement FoodWishListTableViewController
* Implement DetailedRestaurantViewController

## Week 6 - Polish
* Finalize layout and design for View Controllers
* Push to App store
* App Description
* Screenshots