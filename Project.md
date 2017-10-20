# Campers Community

## Problem Statement and Overview
The problem that this website addresses has to do with the inability for a community to form around the recommending, locating, and selecting of campsites in a particular state or region. Depending on the type of campsite, you may need to visit one of several different booking websites, which fragments community formation. 

My intent is to provide a better user experience through the development of a website that is focued first on fostering a community of avid campers by connecting them with each other as well as with key contacts at campgrounds, providing a way for them to provide reviews and recommendations of campgrounds and sites to each other regardless of how that site may be booked, and linking users to the appropriate site when they're ready to book.

## Potential Domain Objects
1. Reviews made by people who have camped at a particular campground or campsite
2. Discussion threads/board
    * Tied to a specific location
    * General threads about gear, recommendations for a region, etc.
3. Favorited locations
    * Visible on a user's provile
    * Visible on location of how many times it's been favorited
4. Wish-listed locations
    * Visible on a user's provile
    * Visible on location of how many times it's been added to a wish list
5. Shared photos of campground/campsite
    * Can be shared just on a user's profile
    * Can be shared on the campground/campsite page

## Potential Users
1. Campers - Registered users wanting to be part of the community
2. Location Managers - A registered user such as the forest service or other manager of a site
3. Anonymous - Someone who hasn't set up an account, but would like to read the reviews or search for a campsite
4. Admin - Manage the registered users and all content uploaded or contributed by registered users

## User Goals
1. Campers
    1. Create a profile
    2. Update their profile
    3. Search for sites in a state/region and meet some speified criteria
    4. Post questions to other campers.
    5. Respond to questions from other campers.
    6. Mark a campsite as a favorite
    7. Add a campsite to their wishlist.
    8. Add a picture of a campsite
2. Location Managers - The forest service or other manager of a site
    1. Create a profile
    2. Claim a campground as the administrator/contact
    3. Update campground information
    4. Respond to posts and questions from Campers
3. Anonymous - Someone who hasn't set up an account, but would like to read the reviews or search for a campsite
    1. Search for campgrounds
    2. See the detail of the campground and campsites
    3. See user reviews of the campground and campsites
4. Admin - Manage the registered users and all content uploaded or contributed by registered users
    1. Add or remove users
    2. Add or remove campgrounds/campsites
    3. Add or remove posts/comments/pictures

## User to User Relationships
1. Campers
    1. Follow another camper
    2. Message with a location manager
2. Location Managers
    1. Message with a camper
    2. Message other location managers
3. Anonymous
    1. Not possible to form relationships with registered users
4. Admin
    1. Message with a camper
    2. message with a location manger

## User to Domain Relationships
1. Campers
    1. Liking a location
    2. Wishlisting a location
2. Location Managers
    1. Updating campground data
    2. Flagging inappropriate comments/posts
3. Anonymous
    1. No relationships with domain objects
4. Admin
    1. Manage user objects
    2. Manage discussion objects

## Domain to Domain Relationships
1. Reviews
    1. Linked to campground
    2. Linked to user object
2. Discussion threads/board
    1. Linked to user object
    2. Linked to other discussion threads
3. Favorited locations
    1. Linked to campground
    2. Linked to user object
4. Wish-listed locations
    1. linked to campground
    2. linked to user object
5. Shared photos of campground/campsite
    1. Linked to campground
    2. linked to user object

## UML Diagram
<div style="width: 640px; height: 480px; margin: 10px; position: relative;"><iframe allowfullscreen frameborder="0" style="width:640px; height:480px" src="https://www.lucidchart.com/documents/embeddedchart/c8c86760-e2ab-465f-81e1-6caadc92cbce" id="U78GdnrNZVpa"></iframe></div>