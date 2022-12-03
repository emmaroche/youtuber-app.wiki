JUnit is an automated testing framework that is designed and written to verify if the added code is working as expected.

JUnit 5 testing was used and written for the code that was added to:
* controllers > YouTuberAPI
* models > Youtuber
* utils > VideoCategoryValidation
* utils > VideoLikedValidation
* utils > VideoWatchedStatusValidation
* utils > Utilities 

## YouTuberAPI tests

<img width="510" alt="Screenshot 2022-12-03 at 17 07 32" src="https://user-images.githubusercontent.com/78028777/205452949-68b97c5a-c7b2-41ee-a9a7-09b30ecafc75.png">


The YouTuberAPITest class includes the tests listed above. In each section it tests for empty sets, populated sets and in some cases already exiting sets. 

## Youtuber tests

<img width="510" alt="Screenshot 2022-12-03 at 17 08 31" src="https://user-images.githubusercontent.com/78028777/205452992-c82a6335-4e13-4cf8-9f0c-b9a1b05af43b.png">

The YoutuberTest class includes the tests listed above. In each section it tests for empty videos, populated videos and in some cases already exiting videos. 

## VideoCategoryValidation tests

<img width="509" alt="Screenshot 2022-12-03 at 17 13 18" src="https://user-images.githubusercontent.com/78028777/205453170-4d226238-5c12-4efa-affa-f1d183bc21f6.png">

The VideoCategoryValidation class includes the tests listed above. The test checks that you are listing one of the following categories: Gaming, Music, Tutorials, Entertainment, Beauty, Comedy.

## VideoLikedValidation tests

<img width="510" alt="Screenshot 2022-12-03 at 17 13 02" src="https://user-images.githubusercontent.com/78028777/205453163-8d4902c4-2c76-47ef-817e-e8c3f8488b9c.png">

The VideoLikedValidation class includes the tests listed above. The test checks that you are listing one of the following liked interaction status's: Liked, Disliked, None.


## VideoWatchedStatusValidation tests

<img width="508" alt="Screenshot 2022-12-03 at 17 12 09" src="https://user-images.githubusercontent.com/78028777/205453118-45ba7659-efba-49bc-aeea-9a0e2817497b.png">

The VideoWatchedStatusValidation class includes the tests listed above. The test checks that you are listing one of the following watched status's: Yet to watch or Watched.

## Utilities tests

<img width="509" alt="Screenshot 2022-12-03 at 17 10 25" src="https://user-images.githubusercontent.com/78028777/205453062-dfabdde7-5926-474c-b272-5baed1d5a240.png">

The UtilitiesTest class includes the tests listed above. The test checks that you are adding a valid range e.g The test checks that you are listing one of the following ratings: 1, 2, 3, 4, 5.

The VideoCategoryValidation, VideoWatchedStatusValidation, VideoLikedValidation and Utilities tests were written for user validation purposes to ensure users can't enter random data that is not related to the specific field.

_All tests designed and written for the youtubers-app passed._