# Camera sensor - Android device
These are also available on the [Notion](https://www.notion.so/mriwa/Backend-Sensor-5922beb3c12845aaad71742e088e4ca9)
## Android Camera API:

We have to choose between Camera2 and CameraX API, the latter is better.

***Camera2 :***     https://developer.android.com/media/camera/camera2 

- More complex, as it provides a lot of controls and flexibility for managing camera hardware
- Offers detailed control over camera functions such as exposure, focus, or capturing RAW images

***CameraX :***     https://developer.android.com/media/camera/camerax

- Simplifies camera implementation by providing an easier-to-use API.
- Includes pre-built use cases for common camera operations (like photo capture and preview), while still allowing for a degree of customization and control.
- Part of Jetpack, easy-to-find support online

Steps to implement CameraX : 

- Add dependencies to gradle
- User permission (add to manifest, check if not granted for request, …)
- Implement local gallery (optional)
- Camera preview (the camera itself)
- Take a photo

Tutorial found : https://www.youtube.com/watch?v=12_iKwGIP64

## QR CODE

[Barcode scanning  |  ML Kit  |  Google for Developers](https://developers.google.com/ml-kit/vision/barcode-scanning)

If we can get the brand (migros) from the QR, we are likely able to get the product.


# Google ML Kit
Using text recognition and image labeling, I think we can get a good label. 

I think the work flow could be like this

### User workflow
- Get a photo
- Run text and image labeling
- Compare both label to get a single one [may require language translation]
- Look up if the label exist in the Ingredient database
- Propose the most likely ingredient from the database to the user.
    - He accept it or not
        - Indirect feedback for the algorithm (success or failure)
### Implementation work flow

#### 1. Photo Acquisition
- Integrate CameraX for capturing photos.
- Implement gallery selection 

#### 2. Text Recognition
- Integrate ML Kit's Text Recognition API.
- Extract text from the captured/selected photo.

#### 3. Image Labeling
- Integrate ML Kit's Image Labeling API.
- Label the photo for objects/entities.

#### 4. Label Comparison and Translation
- Compare extracted text and image labels for matches.
- Use ML Kit's Translation API for non-matching language labels.

#### 5. Database Lookup
- Query the ingredient database with the final label.
- Determine the most likely ingredient match.

#### 6. User Interface for Confirmation
- Display the proposed ingredient to the user.
- Implement accept/reject options for user feedback.

#### 7. Feedback Handling
- Use user feedback to refine the matching algorithm or update the database.

[Text recognition v2  |  ML Kit  |  Google for Developers](https://developers.google.com/ml-kit/vision/text-recognition/v2)

[Image labeling  |  ML Kit  |  Google for Developers](https://developers.google.com/ml-kit/vision/image-labeling)

[Translation  |  ML Kit  |  Google for Developers](https://developers.google.com/ml-kit/language/translation)


# Online recipes scrapping



