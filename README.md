# CleanCity Android starter app

## Included in this prototype
- Android camera capture using the system camera preview.
- Fresh one-time GPS/network location request when the user taps Select live location.
- Complaint description form.
- Local in-session complaint list and demo status.
- Basic Android runtime permission prompts.

## Important limitations
This is a starter prototype, not a deployed civic reporting service.
- The captured photo is only used to confirm capture; it is not persisted or uploaded.
- Reports exist only in the current app session and are lost when the app closes.
- No complaint is sent to a Municipal Council / Nagar Panchayat.
- Official delivery and status updates require a backend and an approved municipal integration/API or another agreed channel.

## Open in Android Studio
1. Install Android Studio (a recent version with Android SDK 35).
2. Extract this ZIP.
3. In Android Studio choose **Open** and select the `CleanCityAndroid` folder.
4. Allow Gradle sync to finish.
5. Run on a physical Android phone (camera and GPS work best on a phone).
6. Grant camera and location permissions when asked.

## Next production steps
1. Confirm the exact Municipal Council/Nagar Panchayat and obtain its complaint API or approved submission channel.
2. Add secure backend storage for reports and photos.
3. Upload photos to secure object storage and save report metadata.
4. Add authentication, duplicate/spam controls, and privacy/retention rules.
5. Add official status updates from the authority (received, assigned, in progress, resolved).
6. Test with the authority before public launch.
