# Required Features
1. Spots (Full CRUD)

This feature allows users to create, read, update, and delete spots.

    * Create: Authenticated users can create new spots by providing details like the spot's name, price, description, and images. Each spot requires a preview image for display in listings.

    * Read: Users can view all spots on the main page. They can also click on a spot to see more details including the spot description, price, and reviews.

    * Update: The owner of a spot can update its details, such as changing the price or adding/removing images.

    * Delete: The owner can delete their spot, removing it from the listings.

***
2. Reviews (Create, Read, Delete)

This feature enables users to post, view, and delete reviews for spots.

    * Create: Authenticated users can leave reviews on any spot they have stayed at, including a star rating and text comments.

    * Read: All users can read reviews left by others on a spot's detail page.

    * Delete: Users can delete their own reviews if they change their mind or need to update their feedback.
***
# Future Bonus Maybe Feature List
1. Images (Spots & Reviews)

This feature enables users to upload and view images for spots and reviews, enhancing the user experience by allowing visual context.
Spots Images:

    * Create:
        Hosts or authenticated users can upload images to showcase their spot (e.g., photos of rooms, amenities, or location).
        Users can upload multiple images for each spot.
        Users can mark one image as the "preview" image (main image for the spot).
    * Read:
        All users can view images uploaded by the host when viewing a spot’s detail page.
        Images are displayed in a gallery or slideshow format for easy viewing.
    * Delete:
        Hosts or users who uploaded the images can delete or update their images.
        The app may have a confirmation dialog before allowing deletion.

Review Images:

    * Create:
        Authenticated users can upload images to accompany their reviews. This adds more context to the user’s experience.
        Users can upload one or more images alongside their review.
    * Read:
        All users can view images associated with reviews when reading them.
        Images can be displayed as part of the review text or in a gallery format.
    * Delete:
        Users can delete their review images if they no longer wish to display them, along with the text of the review.
***
2. Favorites

This feature allows users to mark spots as their favorite, enabling them to easily access and revisit those spots later.
Create:

    Add to Favorites:
        Authenticated users can mark a spot as a favorite by clicking a heart or star icon on the spot's detail page.
        Users can add multiple spots to their favorites list, helping them to save spots they might want to stay at in the future.

Read:

    View Favorites:
        Users can access a “Favorites” page or section within their profile to view all the spots they have favorited.
        Spots in the favorites list are displayed with key details, such as name, location, price, and a preview image.

Delete:

    Remove from Favorites:
        Users can remove spots from their favorites list by clicking the heart or star icon again on the spot's detail page.
        Once removed, the spot will no longer appear in the user’s favorites list.