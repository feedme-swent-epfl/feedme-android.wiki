# Camera sensor - Android device
These are also available on the Notion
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

## 

# Online recipes scrapping



# Google ML Kit