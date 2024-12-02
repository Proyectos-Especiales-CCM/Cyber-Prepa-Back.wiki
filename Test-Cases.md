# List of test cases

## Important Notes

1. :bangbang: For the tests to run successfully, the `DEBUG` setting in the env variables must be set to `True`. In case it's not defined it will default to `False` and the tests will fail. :bangbang:

## Index

1. [Health Check](#health-check)
1. [Logs](#logs)
1. [Game](#game)
1. [Image](#image)
1. [Play](#play)
1. [Sanction](#sanction)
1. [Student](#student)
1. [Websocket](#websocket)
1. [User](#user)

## Health Check

**Location:** `main/tests.py`

### `test_health_check`

- **Description:** Verify that the health check endpoint returns a `200 OK` response.
- **Expected Outcome:** The health check endpoint returns a `200 OK` response.

## Logs

**Location:** `main/tests.py`

**Setup:**

1. Creates 10 exactly equal log entries.
2. Creates 1 active non-admin user.
3. Creates 1 active admin user.
4. Creates 1 inactive admin user.

### `test_logs_success`

- **Description:** Test successful scenarios for the  endpoint.
- **Checks:**
  - Successfully retrieve the default number of  as an admin (`200 OK`).
    - Verify the number of  retrieved is `10`.
  - Successfully retrieve a specific number of  using the `lines` parameter (`200 OK`).
    - Verify the number of  matches the requested value (e.g., `5` ).
  - Handle requests for more  than available by returning only the existing .

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_logs_fail`

- **Description:** Validate error scenarios for the  endpoint.
- **Checks:**
  - Fail to access  without authentication (`401 Unauthorized`).
  - Fail to access  as a regular user (`403 Forbidden`).
    - Verify the response contains the error message: `{"detail": "You do not have permission to perform this action."}`.
  - Fail to access  as an inactive admin (`401 Unauthorized`).
    - Verify the response contains the error message: `{"code": "user_inactive", "detail": "User is inactive"}`.
  - Fail to access  with an invalid `lines` parameter (`400 Bad Request`).
    - Verify the response contains the error message: `{"detail": "'lines' parameter must be a valid integer."}`.
  - Fail to access  with a negative `lines` parameter (`400 Bad Request`).
    - Verify the response contains the error message: `{"detail": "'lines' parameter must be non-negative."}`.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

## Game

**Location:** `rental/tests/test_game.py`

Here is the markdown structure for the `GameTests` class based on the provided code:

---

**Setup:**

1. **Creates 3 users:**
    - A non-admin user.
    - An active admin user.
    - An inactive admin user.
2. **Creates 3 students:**
    - [a01656583, a01656584, a01656585]
3. **Creates 2 images:**
    - `game_card_image_test.png`: A red 100x100 image.
    - `game_card_image_test_2.png`: Another red 100x100 image.
4. **Creates 3 games:**
    - **Xbox**: A game with the first image.
    - **Futbolito 1**: A game with the first image.
    - **Futbolito 2**: A game with no image.
5. **Creates 4 plays:**
    - **Old Play**: `a01656585` (Jane Doe) played on Xbox (ended).
    - **Play 1**: `a01656583` (Diego Jacobo Martinez) played on Xbox (not ended).
    - **Play 2**: `a01656584` (Jhon Doe) played on Xbox (not ended).
    - **Play 3**: `a01656585` (Jane Doe) played on Futbolito 1 (not ended).
6. **Set start time for games:**
    - **Xbox**: Set start time to the first play (`a01656583`).
    - **Futbolito 1**: Set start time to the play (`a01656585`).

### `test_setUp Game`

- **Description:** Verify that the `setUp` method initializes the required data properly.
- **Expected Outcome:**
  - Correct number of users, games, students, and plays are created and match the expected counts.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_game_created`

- **Description:** Ensure that games are created correctly with expected properties.
- **Expected Outcome:**
  - Correct count of games.
  - Verify properties like `name`, `show`, `start_time`, and related `plays`.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_game__get_plays`

- **Description:** Verify that `_get_plays` returns the correct plays for each game.
- **Expected Outcome:**
  - Each game returns the expected number of associated plays.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_game__end_all_plays`

- **Description:** Test the functionality of `_end_all_plays` to ensure all associated plays are marked as ended.
- **Expected Outcome:**
  - All plays for each game are ended, reducing their active count to zero.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_games_api_read_list_success`

- **Description:** Test the API's ability to list games successfully.
- **Checks:**
  - Admin user can list all games with correct data.
  - Non-admin user can list all games with correct data.
  - Unauthenticated user can list all games with correct data.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_games_api_read_list_fail`

  **Description:** Verify failure scenarios when listing games via the API.
  **Checks:**

- Inactive admin user receives a 401 Unauthorized response.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_games_api_create_success`

- **Description:** Ensure that an admin user can create a game successfully via the API.
- **Expected Outcome:**
  - Status code is 201 Created.
  - The new game is created with correct attributes.
  - Total game count increases by 1.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_games_api_create_fail`

- **Description:** Test failure scenarios when creating a game via the API.
- **Checks:**
  - Unauthenticated user receives a 401 Unauthorized response.
  - Non-admin user receives a 403 Forbidden response.
  - Attempting to create a game with an existing name results in a 400 Bad Request response.
  - Attempting to create a game without a name results in a 400 Bad Request response.
  - Inactive admin user receives a 401 Unauthorized response.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_games_api_read_detail_success`

- **Description:** Verify that game details can be read successfully by different types of users.
- **Expected Outcome:**
  - **Admin User:** Can read game details with correct attributes (`name`, `show`, `image`, `start_time`, and `plays` count).
  - **Non-Admin User:** Can read game details with the same expected attributes.
  - **Unauthenticated User:** Can read game details with correct attributes.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_games_api_read_detail_fail`

- **Description:** Verify that reading game details fails under invalid conditions.
- **Expected Outcome:**
  - **Invalid ID:** Returns a 404 status code.
  - **Inactive Admin User:** Returns a 401 status code.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_games_api_update_success`

- **Description:** Verify that game attributes can be updated successfully by an admin user.
- **Expected Outcome:**
  - **PUT Request:** Updates all game fields (`name`, `show`, and `image`) with correct values.
  - **PATCH Request:** Updates individual fields like `show` without creating a new game.
  - Ensure no additional games are created.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_games_api_update_fail`

- **Description:** Verify that updating a game fails under invalid conditions.
- **Expected Outcome:**
  - **Unauthenticated User:** Returns a 401 status code.
  - **Non-Admin User:** Returns a 403 status code for both `PUT` and `PATCH`.
  - **Existing Name:** Returns a 400 status code.
  - **Empty Name:** Returns a 400 status code.
  - **Inactive Admin User:** Returns a 401 status code.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_games_api_delete_success`

- **Description:** Verify that a game can be deleted successfully by an admin user.
- **Expected Outcome:**
  - **Admin User:** Deletes the game and reduces the total game count.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_games_api_delete_fail`

- **Description:** Verify that deleting a game fails under invalid conditions.
- **Checks:**
  - **Unauthenticated User:** Returns a 401 status code.
  - **Non-Admin User:** Returns a 403 status code.
  - **Invalid ID:** Returns a 404 status code.
  - **Inactive Admin User:** Returns a 401 status code.
  - **Game with Plays:** Returns a 400 status code, ensuring the game is not deleted.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_games_api_end_all_plays_success`

- **Description:** Verify that all plays of a game can be ended successfully by authorized users.
- **Expected Outcome:**
  - **Admin User:** Ends all plays for the specified game and updates related attributes (`name`, `show`, `image`, `start_time`, and `plays` count).
  - **Non-Admin User:** Can also end all plays for their games.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_games_api_end_all_plays_fail`

- **Description:** Verify that ending all plays fails under invalid conditions.
- **Expected Outcome:**
  - **Unauthenticated User:** Returns a 401 status code.
  - **Inactive Admin User:** Returns a 401 status code.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_games_api_read_null_image`

- **Description:** Verify that a game with no image can be read successfully.
- **Expected Outcome:**
  - **Admin User:** Can read the game details with a `null` image.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

## Image

**Location:** `rental/tests/test_image.py`

**Setup:**

1. Create helper functions.
    - `createTempImage`: This function creates a temporary black image of size 100x100 pixels, saves it as a PNG in a BytesIO object, and returns a SimpleUploadedFile containing the image.
    - `createImage`: This function creates a red image of size 100x100 pixels, saves it to the file system with a unique name based on the current count of Image objects, and returns a new Image object created from the saved image file path.
2. Create 3 users:
    - User 1 is a regular user.
    - User 2 is an admin user.
    - User 3 is an inactive admin user.
3. Creates an image to use in the tests via the `createImage` helper function.

### `test_images_api_read_list_success`

- **Description:** Verify that an authenticated admin user can retrieve the list of all images.
- **Checks:**
  - **Admin User:**
    - Returns a 200 status code.
    - Returns the correct number of images in the database.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_images_api_read_list_fail`

- **Description:** Verify access restrictions for listing images.
- **Checks:**
  - **Unauthenticated User:** Returns a 401 status code.
  - **Non-Admin User:** Returns a 403 status code.
  - **Inactive Admin User:** Returns a 401 status code.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_images_api_read_detail_success`

- **Description:** Verify that an authenticated admin user can retrieve details of an image.
- **Checks:**
  - **Admin User:**
    - Returns a 200 status code.
    - Image ID matches the requested ID.
    - Image URL matches the expected regex pattern.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_images_api_read_detail_fail`

- **Description:** Verify access restrictions for retrieving image details.
- **Checks:**
  - **Unauthenticated User:** Returns a 401 status code.
  - **Non-Admin User:** Returns a 403 status code.
  - **Inactive Admin User:** Returns a 401 status code.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_images_api_create_success`

- **Description:** Verify that an authenticated admin user can create an image.
- **Checks:**
  - **Admin User:**
    - Returns a 201 status code.
    - Increases the image count in the database by one.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_images_api_create_fail`

- **Description:** Verify access restrictions for creating images.
- **Checks:**
  - **Unauthenticated User:** Returns a 401 status code.
  - **Non-Admin User:** Returns a 403 status code.
  - **Inactive Admin User:** Returns a 401 status code.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_images_api_update_fail`

- **Description:** Verify that updating an image is not allowed, even for an authenticated admin user.
- **Checks:**
  - **Admin User:**
    - Returns a 405 status code.
    - Image count in the database remains unchanged.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_images_api_delete_success`

- **Description:** Verify that an authenticated admin user can delete an image.
- **Checks:**
  - **Admin User:**
    - Returns a 204 status code.
    - Decreases the image count in the database by one.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_images_api_delete_fail`

- **Description:** Verify access restrictions for deleting images.
- **Checks:**
  - **Unauthenticated User:** Returns a 401 status code.
  - **Non-Admin User:** Returns a 403 status code.
  - **Inactive Admin User:** Returns a 401 status code.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

## Play

**Location:** `rental/tests/test_play.py`

**Setup:**

1. Creates 3 users:
    - Non-admin user.
    - Active admin user.
    - Inactive admin user.
2. Creates 6 students:
    - [a01656583, a01656584, a01656585, a01656586, a01656587, a01656588]
    - :bangbang: **Do not create student A01656590**, as it’s reserved for testing invalid student ID.
3. Creates 6 Games:
    - 2 with active plays and time under 50 minutes:
        - [Xbox 1, Xbox 2]
    - 2 with active plays and expired time (50 minutes or more):
        - [Futbolito 1, Futbolito 2]
    - 2 with no active plays:
        - [Billar 1, Billar 2]
4. Creates sample plays:
    - **Play for student a01656585**: Played on Xbox 1 (10 minutes ago).
    - **Play for student a01656583**: Played on Xbox 1 (10 minutes ago).
    - **Play for student a01656584**: Played on Xbox 1 (10 minutes ago).
    - **Play for student a01656587**: Played on Xbox 2 (5 minutes ago).
    - **Play for student a01656585**: Played on Futbolito 1 (1 hour ago).
    - **Play for student a01656586**: Played on Futbolito 2 (1 hour ago).
    - **Play for student a01656585**: Played on Billar 1 (ended).
    - **Play for student a01656589**: Played on Xbox 1 (ended, 1 hour ago).
5. Creates 1 sanction:
    - Sanction for student **a01656588** due to "No regresar el juego", ending in 1 day.

### `test_setUp`

- **Description:** Verify that the sample data is correctly set up.
- **Checks:**
  - **Users Count:** Ensures the correct number of users is created.
  - **Games Count:** Ensures the correct number of games is created.
  - **Students Count:** Ensures the correct number of students is created.
  - **Plays Count:** Ensures the correct number of plays is created.
  - **Xbox Games Configuration:**
    - `Xbox 1` should have 2 plays and the correct start time.
    - `Xbox 2` should have 1 play and the correct start time.
  - **Futbolito Games Configuration:**
    - `Futbolito 1` should have 1 play and the correct start time.
    - `Futbolito 2` should have 1 play and the correct start time.
  - **Billar Games Configuration:**
    - `Billar 1` should have no plays and `None` start time.
    - `Billar 2` should have no plays and `None` start time.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_play_created`

- **Description:** Verify that plays are correctly created and associated with the correct students and games.
- **Checks:**
  - **Play 1:** Student ID: `a01656585` Game: `Xbox 1` Ended: `True` Time: Not `None`
  - **Play 2:** Student ID: `a01656583` Game: `Xbox 1` Ended: `False` Time: Not `None`
  - **Play 3:** Student ID: `a01656584` Game: `Xbox 1` Ended: `False` Time: Not `None`
  - **Play 4:** Student ID: `a01656587` Game: `Xbox 2` Ended: `False` Time: Not `None`
  - **Play 5:** Student ID: `a01656585` Game: `Futbolito 1` Ended: `False` Time: Not `None`
  - **Play 6:** Student ID: `a01656586` Game: `Futbolito 2` Ended: `False` Time: Not `None`
  - **Play 7:** Student ID: `a01656585` Game: `Billar 1` Ended: `True` Time: Not `None`

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_read_list_success`

- **Description:** Verify that a list of plays can be retrieved successfully by both admin and non-admin users.
- **Checks:**
  - **Admin User:** Returns a list of plays with a status code of 200.
  - **Non-Admin User:** Returns a list of plays with a status code of 200.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_read_list_fail`

- **Description:** Verify that listing plays fails under invalid conditions.
- **Checks:**
  - **Unauthenticated User:** Returns a 401 status code.
  - **Inactive Admin User:** Returns a 401 status code.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_create_success_case_1`

- **Description:** Verify that creating a play works when the game has no active plays, and the game start time is correctly set.
- **Expected Outcome:**
  - **Admin User:** Successfully creates a play, and the game's start time is updated to match the play's time.
  - **Non-Admin User:** Successfully creates a play for a different game, and the game's start time is updated.
  - **Plays Count:** The total number of plays increases by 2.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_create_success_case_2`

- **Description:** Verify that creating a play works when the game has active plays, and the game's start time does not change unless required.
- **Expected Outcome:**
  - **Admin User:** Successfully creates a play for a game with active plays, and the game's start time remains unchanged.
  - **Non-Admin User:** Successfully creates a play for a different game with active plays, and the game's start time remains unchanged.
  - **Plays Count:** The total number of plays increases by 2.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_create_fail_case_1`

- **Description:** Verify that creating a play fails if the student is already playing a game.
- **Checks:**
  - **Student A01656583:** Returns a 400 status code with the message "Student is already playing."

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_create_fail_case_2`

- **Description:** Verify that creating a play fails if the student has already played today.
- **Checks:**
  - **Student A01656589:** Returns a 400 status code with the message "Student has already played today."

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_create_fail_case_3`

- **Description:** Verify that creating a play fails if the student has already played 3 times this week.
- **Checks:**
  - **Student:** Returns a 400 status code with an appropriate message.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_create_fail_case_4`

- **Description:** Verify that creating a play fails if the student has sanctions.
- **Checks:**
  - **Student A01656588:** Returns a 400 status code with the message "Student has sanctions."

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_create_fail_case_5`

- **Description:** Verify that creating a play fails if the game has expired (50 minutes or more).
- **Checks:**
  - **Expired Game:** Returns a 400 status code with the message "Game time has expired."

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_create_fail_case_6`

- **Description:** Verify that creating a play fails if the game does not exist.
- **Checks:**
  - **Nonexistent Game:** Returns a 400 status code with the message "Game does not exist."

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_create_fail_case_7`

- **Description:** Verify that creating a play fails if the student ID does not match the required format.
- **Checks:**
  - **Invalid Student ID (a0165658O):** Returns a 400 status code with the message "Invalid student id."

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_create_fail_case_8`

- **Description:** Verify that creating a play fails if the user is unauthenticated.
- **Checks:**
  - **Unauthenticated User:** Returns a 401 status code.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_create_fail_case_9`

- **Description:** Verify that creating a play fails if the user is inactive.
- **Checks:**
  - **Inactive Admin User:** Returns a 401 status code.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_read_detail_success`

- **Description:** Verify that a play can be read successfully by both admin and non-admin users.
- **Checks:**
  - **Admin User:** Returns a 200 status code with the correct student and game details.
  - **Non-Admin User:** Returns a 200 status code with the correct student and game details.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_read_detail_fail`

- **Description:** Verify that reading a play fails under invalid conditions.
- **Checks:**
  - **Unauthenticated User:** Returns a 401 status code.
  - **Inactive Admin User:** Returns a 401 status code.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_update_success`

- **Description:** Verify that the play game field can be updated successfully by an admin user and a non-admin user.
- **Checks:**
  - **Admin User:** Successfully updates the play and checks fields such as `student`, `game`, `ended`, and `time`.
  - **Non-Admin User:** Successfully updates the play and verifies `ended` is set to `True`.
  - **Play Count:** Ensures no new plays are created after the update.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_update_success_case_1`

- **Description:** Test case when the game field is updated to a game with no active plays.
- **Checks:**
  - **Admin User:** Successfully updates the play and verifies that the `start_time` of the new game matches the play’s time.
  - **Play Count:** Ensures no new plays are created after the update.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_update_success_case_2`

- **Description:** Test case when the game field is updated to a game with active plays and time under 50 minutes.
- **Checks:**
  - **Admin User:** Successfully updates the play and ensures the new game’s `start_time` does not match the previous game’s `start_time`.
  - **Play Count:** Confirms no new plays are created after the update.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_update_success_case_3`

- **Description:** Test case when the play hasn’t ended yet, and the play time hasn’t passed 50 minutes.
- **Checks:**
  - **Admin User:** Successfully updates the play and verifies the play’s details.
  - **Play Count:** Confirms no new plays are created after the update.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_update_fail`

- **Description:** Verify that updating a play fails under invalid conditions.
- **Checks:**
  - **Unauthenticated User:** Returns a 401 status code.
  - **Inactive Admin User:** Returns a 401 status code.
  - **Play Count:** Ensures no new plays are created when the update fails.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_update_fail_case_1`

- **Description:** Test case when the game field is updated to a game with active plays and time over 50 minutes.
- **Checks:**
  - **Admin User:** Returns a 400 status code with the message "Game time has expired."

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_update_fail_case_2`

- **Description:** Test case when the play game field is updated from a game with time over 50 minutes.
- **Checks:**
  - **Admin User:** Returns a 400 status code with the message "Game time has expired."

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_update_fail_case_3`

- **Description:** Test case when the play time has passed 50 minutes.
- **Checks:**
  - **Admin User:** Returns a 400 status code with the message "Play time has expired."

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_update_fail_case_4`

- **Description:** Test case when the play is being updated via the PUT method, which is not allowed.
- **Checks:**
  - **Admin User:** Returns a 405 status code with the message 'Method "PUT" not allowed.'
  - **Play Count:** Ensures no plays are updated when using the PUT method.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_delete_success`

- **Description:** Verify that a play can be deleted successfully by both admin and non-admin users.
- **Checks:**
  - **Admin User:** Successfully deletes the play.
  - **Non-Admin User:** Successfully deletes the play.
  - **Play Count:** Confirms that two plays are deleted after the operations.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_plays_api_delete_fail`

- **Description:** Verify that deleting a play fails under invalid conditions.
- **Checks:**
  - **Unauthenticated User:** Returns a 401 status code.
  - **Inactive Admin User:** Returns a 401 status code.
  - **Play Count:** Ensures no plays are deleted when the operation fails.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

## Sanction

**Location:** `rental/tests/test_sanction.py`

**Setup:**

1. Creates 3 users.
    - User 1 is a regular user.
    - User 2 is an admin user.
    - User 3 is an inactive admin user.
2. Creates 6 students.
    - [a01656583, a01656584, a01656585, a01656586, a01656587, a01656588]
        - **a01656583** currently playing on Xbox 1.
        - **a01656584** currently playing on Xbox 1.
        - **a01656585** played on Xbox 1 and Fubtbolito 1. Currently not playing.
        - **a01656586** played on Fubtbolito 2. Currently not playing.
        - **a01656587** currently playing on Xbox 2.
    - :bangbang: Don't create student A01656590 as it's a reserved student id. :bangbang:
3. Creates 6 Games:
    - 2 with active plays and time under 50 minutes
    - 2 with active plays and expired time (50 minutes or more)
    - 2 with no active plays
4. Creates 2 Sanctions:
    - Sanctions ending time is 1 day after.
    - Students with sanctions are [a01656588, a01656583]

### `test_sanctions_api_read_list_success`

- **Description:** Ensure that an authenticated user can read all sanctions.
- **Expected Outcome:**
  - The response status code should be `200 OK`.
  - The number of sanctions returned should match the expected count (`self.sanctions_count`).

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_sanctions_api_read_list_fail`

- **Description:** Test scenarios for failing to read sanctions.
- **Checks:**
  - Non-authenticated users should receive a `401 Unauthorized` response.
  - Inactive admin users should receive a `401 Unauthorized` response.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_sanctions_api_create_success`

- **Description:** Validate successful creation of sanctions.
- **Checks:**
  - Admin users should be able to create a sanction and receive a `201 Created` status code.
  - Regular users should also be able to create a sanction successfully, receiving a `201 Created` status code.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_sanctions_api_create_fail`

- **Description:** Test cases for unsuccessfully creating a sanction.
- **Checks:**
  - Non-authenticated users should receive a `401 Unauthorized` response.
  - Inactive admin users should receive a `401 Unauthorized` response.
  - Invalid student IDs should result in a `400 Bad Request` response.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_sanctions_api_read_detail_success`

- **Description:** Ensure that an authenticated user can read a specific sanction.
- **Expected Outcome:** The response status code should be `200 OK`.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_sanctions_api_read_detail_fail`

- **Description:** Test scenarios where reading a sanction fails.
- **Checks:**
  - Non-authenticated users should receive a `401 Unauthorized` response.
  - Trying to read a non-existing sanction should return a `404 Not Found` response.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_sanctions_update_fail`

- **Description:** Test scenarios for failing to update a sanction.
- **Checks:**
  - Attempting to update a non-existing sanction should result in a `404 Not Found` response.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_sanctions_update_success`

- **Description:** Verify that an authenticated user can update an existing sanction.
- **Expected Outcome:** The response status code should be `200 OK`.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_delete_sanction_success`

- **Description:** Ensure that a user can delete a specific sanction.
- **Expected Outcome:**
  - The response status code should be `204 No Content`.
  - The total count of sanctions should decrease by 1.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_delete_sanction_fail`

- **Description:** Test failure scenarios for deleting a sanction.
- **Checks:**
  - Non-authenticated users should receive a `401 Unauthorized` response.
  - Trying to delete a non-existing sanction should result in a `404 Not Found` response.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

## Student

**Location:** `rental/tests/test_student.py`

**Setup:**

1. Creates 1 active non-admin user.
2. Creates 1 active admin user.
3. Creates 3 students.
    - Student 3 has a sanction.
4. Creates 1 game.
    - Adds student 1 to the game.
    - Adds an ended play to the game for student 3.
5. Creates 1 sanction.
    - Sanction is assigned to student 3 and the ended play.

### `test_setUp Student`

- **Description:** Ensure the `setUp` method correctly initializes the sample data for users, students, games, plays, and sanctions.
- **Expected Outcome:**
  - Two users (a regular user and an admin user) are created.
  - Three students are created.
  - One game is created.
  - Two plays are created.
  - One sanction is created.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_student_created`

- **Description:** Verify that students were correctly created with the right attributes and that their `forgoten_id` field is set to `False`.
- **Checks:**
  - The number of students should be 3.
  - Student attributes such as `id`, `name`, and `hash` should be correctly set.
  - `forgoten_id` should be `False` for all students.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_student__is_playing`

- **Description:** Test the `_is_playing()` method for students, which determines if a student is currently playing.
- **Checks:**
  - Ensure the first student is playing (`True`).
  - Ensure the second and third students are not playing (`False`).

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_student__get_played_today`

- **Description:** Validate the `_get_played_today()` method that counts the number of plays a student has made today.
- **Checks:**
  - The first student should have 1 play today.
  - The second student should have 0 plays today.
  - The third student should have 1 play today.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_student__get_weekly_plays`

- **Description:** Verify the `_get_weekly_plays()` method to ensure it returns the number of plays a student has made within the current week.
- **Checks:**
  - The first student should have 1 play this week.
  - The second student should have 0 plays this week.
  - The third student should have 1 play this week.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_student__get_sanctions_number`

- **Description:** Test the `_get_sanctions_number()` method to count the number of sanctions a student has received.
- **Checks:**
  - The first and second students should have 0 sanctions.
  - The third student should have 1 sanction.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_students_api_read_list_success`

- **Description:** Ensure an authenticated admin can list all students via the API.
- **Expected Outcome:** The admin user should successfully retrieve a list of all 3 students.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_students_api_read_list_fail`

- **Description:** Validate API response when a non-authenticated or non-admin user tries to list all students.
- **Checks:**
  - A non-authenticated user receives a `401 Unauthorized` response.
  - A non-admin user receives a `403 Forbidden` response.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_students_api_create_success`

- **Description:** Verify that an authenticated admin can successfully create a student via the API.
- **Checks:**
  - The new student should be created with the correct `id`, `name`, and `forgoten_id` set to `False`.
  - The total number of students should increase by 1.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_students_api_create_fail`

- **Description:** Validate failure cases for creating a student via the API.
- **Checks:**
  - A non-authenticated user receives a `401 Unauthorized` response.
  - A non-admin user receives a `403 Forbidden` response.
  - Invalid student `id` values result in a `400 Bad Request` response.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_students_api_read_detail_success`

- **Description:** Ensure an authenticated admin can successfully retrieve a student's details via the API.
- **Expected Outcome:** The API should return the correct student details such as `id`, `name`, and `forgoten_id`.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_students_api_read_detail_fail`

- **Description:** Test failure scenarios when trying to read a student's details via the API.
- **Checks:**
  - A non-authenticated user receives a `401 Unauthorized` response.
  - A non-admin user receives a `403 Forbidden` response.
  - A request for a non-existing student returns a `404 Not Found` response.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_students_api_delete_success`

- **Description:** Verify that an admin can successfully delete a student via the API.
- **Expected Outcome:** The student should be deleted, and the total number of students should decrease by 1.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_students_api_delete_fail`

- **Description:** Test failure scenarios when trying to delete a student via the API.
- **Checks:**
  - A non-authenticated user receives a `401 Unauthorized` response.
  - A non-admin user receives a `403 Forbidden` response.
  - A request to delete a non-existing student returns a `404 Not Found` response.
  - A student with associated plays or sanctions cannot be deleted, returning a `400 Bad Request` response.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

## Websocket

**Location:** `rental/tests/test_websocket.py`

### `test_consumer`

- **Description:** Test the WebSocket consumer for handling updates.
- **Steps:**
  - **Connect and check functionality:**
    - Establish a WebSocket connection to the endpoint `/ws/updates/` using `WebsocketCommunicator`.
    - Verify the connection is successful using `assertTrue`.
  
  - **Test: Plays Update Case (Successful Message):**
    - Send a JSON message with the content: `{"message": "Plays updated", "sender": "diego", "info": 1}`.
    - Verify the WebSocket response matches the sent message.
  
  - **Test: Other Updates (Successful Message):**
    - Send a different JSON message with the content: `{"message": "Games updated", "sender": "diego"}`.
    - Verify the WebSocket response matches the sent message.
  
  - **Disconnect WebSocket:**
    - Close the WebSocket connection by calling `await communicator.disconnect()`.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

## User

**Location:** `user/tests.py`

**Setup:**

1. Creates 1 active non-admin user.
2. Creates 1 active admin user.
3. Creates 1 inactive admin user.

### `test_setUp User`

- **Description:** Verify that the `setUp` method creates the expected number of users.
- **Expected Outcome:** Three users are created.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_user_created`

- **Description:** Validate the attributes and group membership of the created users.
- **Checks:**
  - Verify email, staff status, active status, superuser status, and password validity.
  - Ensure `admin` group membership is assigned correctly.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_user_tokens`

- **Description:** Test token generation and usage for users.
- **Checks:**
  - Validate access and refresh token retrieval for an active user.
  - Confirm token request fails for an inactive user.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_users_api_read_list_success`

- **Description:** Ensure users can be listed by an authenticated admin.
- **Expected Outcome:** Admin user successfully lists all users, response contains 3 users.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_users_api_read_list_fail`

- **Description:** Validate API responses for unauthorized or restricted user actions.
- **Checks:**
  - Non-authenticated user receives a `401 Unauthorized` response.
  - Non-admin user receives a `403 Forbidden` response.
  - Inactive admin user receives a `401 Unauthorized` response.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_users_api_create_success`

- **Description:** Validate user creation via API.
- **Checks:**
  - Successfully create an admin user.
  - Successfully create a non-admin user with explicit `is_admin=False`.
  - Successfully create a non-admin user without specifying `is_admin`.
  - Verify the total number of users after creation.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_users_api_create_fail`

- **Description:** Validate errors and constraints during user creation.
- **Checks:**
  - Fail to create a user without authentication (`401 Unauthorized`).
  - Fail to create a user without an email (`400 Bad Request`).
  - Fail to create a user without a password (`400 Bad Request`).
  - Fail to create a user with invalid passwords (e.g., too short, no special characters).
  - Fail to create a user with invalid email formats.
  - Fail to create a user with an already existing email (`400 Bad Request`).
  - Fail to create a user as a non-admin user (`403 Forbidden`).
  - Fail to create a user as an inactive admin user (`401 Unauthorized`).

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_users_api_read_detail_success`

- **Description:** Validate reading user details.
- **Checks:**
  - Admin can successfully read another user's details.
  - Non-admin can successfully read their own details.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_users_api_read_detail_fail`

- **Description:** Validate errors when reading user details.
- **Checks:**
  - Fail to read user details without authentication (`401 Unauthorized`).
  - Fail to read non-existing user's details as admin (`404 Not Found`).
  - Fail to read another user's details as a non-admin (`403 Forbidden`).
  - Fail to read another user's details as an inactive admin (`401 Unauthorized`).

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_users_api_update_success`

- **Description:** Test updating users with valid input.
- **Checks:**
  - Successfully update own user data (e.g., password).
  - Successfully update another user's complete data as an admin, including email, password, `is_admin`, and `is_active`.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_users_api_update_fail`

- **Description:** Validate errors when updating user details.
- **Checks:**
  - Fail to update user details without authentication (`401 Unauthorized`).
  - Fail to update non-existing user details (`404 Not Found`).
  - Fail to update another user's details as a non-admin (`403 Forbidden`).
  - Fail to update own details with invalid passwords (`400 Bad Request`).
  - Fail to update own details with invalid email formats (`400 Bad Request`).
  - Fail to update own details with an already existing email (`400 Bad Request`).
  - Fail to update own `is_admin` status as a non-admin (`403 Forbidden`).
  - Fail to update own `is_active` status as a non-admin (`403 Forbidden`).
  - Fail to update own `is_staff` status as a non-admin (`403 Forbidden`).
  - Fail to update own `is_active` status as an inactive admin (`401 Unauthorized`).

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_users_api_me_success`

- **Description:** Test reading own user details.
- **Checks:**
  - Successfully read own user details, including id, email, theme, and `is_active` status.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_users_api_me_fail`

- **Description:** Validate errors when reading own user details.
- **Checks:**
  - Fail to read own user details without authentication (`401 Unauthorized`).
  - Fail to read own user details as an inactive user (`401 Unauthorized`).

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_users_api_reset_password_success`

- **Description:** Test initiating the password reset process with valid input.
- **Checks:**
  - Successfully initiate password reset for a valid user (`204 No Content`).
  - Verify that a password reset email is sent with the correct subject, recipient, sender, and reset link containing a token.
  - Extract the token from the email body and confirm it is stored in the cache associated with the correct user ID.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_users_api_reset_password_fail`

- **Description:** Validate errors and edge cases for initiating the password reset process.
- **Checks:**
  - Fail to reset the password for a non-existing user (`204 No Content` with no email sent).
  - Fail to reset the password for an inactive user (`204 No Content` with no email sent).
  - Fail to reset the password with an empty request body (`204 No Content` with no email sent).
  - Confirm that no email is sent in all failure scenarios.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_users_api_reset_password_confirm_success`

- **Description:** Test confirming the password reset process with valid input.
- **Checks:**
  - Successfully initiate the password reset process and retrieve the token from the email.
  - Confirm the password reset with a valid token and a new password (`204 No Content`).
  - Verify that the user's password is updated correctly.

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>

### `test_users_api_reset_password_confirm_fail`

- **Description:** Validate errors for confirming the password reset process.
- **Checks:**
  - Fail to confirm password reset with an invalid token (`400 Bad Request` with error message `{"detail": "Invalid token."}`).
  - Fail to confirm password reset with an empty request body (`400 Bad Request`).
  - Fail to confirm password reset with an invalid password (e.g., too short, weak) (`400 Bad Request`).

<div style="text-align: right;"><a style="margin-left: auto" href="#index">Return to Index</a></div>
