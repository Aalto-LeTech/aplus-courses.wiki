# Overview
This page lists all A+ API endpoints that are accessed by the plugin. Unless otherwise specified, all calls to A+ API are authenticated using the token provided by the user.

## Endpoint: Get user instance
Endpoint URI: `https://plus.cs.aalto.fi/api/v2/users/me/`

This is used in two ways:
1. When the user provides an authentication token, this API is called as a simple check for the token's validity.
2. This API returns the user's name, which we display in the top right corner of the A+ Courses tool window.

## Endpoint: Get course instance
Endpoint URI: `https://plus.cs.aalto.fi/api/v2/courses/{courseId}/` where `courseId` is an integer representing the course ID (e.g. 197 = Ohjelmointi 1, 2021 edition)

This endpoint returns a list of URLs which we can access to get detailed information about the course and the user's progress. The contents of this API are reflected in the plugin's class `APlusExerciseDataSource`.

## Endpoint: Get course exercises list
Endpoint URI: `https://plus.cs.aalto.fi/api/v2/courses/{courseId}/exercises/` where `courseId` is an integer representing the course ID.

This endpoint is used to get the list of exercises in the course. Note that it doesn't contain the actual exercise details - it only has the chapter names, exercise names, submission count and some other metadata. This data is used to fill the Assignments view in the A+ Courses tool window.
When a user expands some chapter, detailed data is fetched using other endpoints.