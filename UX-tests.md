# UX-tests

## Goals

### 1. Create an account

#### Pros
- User expected the login/sign-up page to be where it actually was.

#### Cons
- After successful sign-up, the user expected that login would happen automatically;
- The sign-up button should be on the side menu as well;
- Admin username should be reserved;
- Font makes it impossible to differentiate case-sensitivity;
- There's no space trimming.

### 2. Create your own workout

#### Pros
- Being logged in, the user found the 'add workout' button quickly;
- Clean UI;
- *The IPhone-breaking symbol doesn't break the app.*

#### Cons
- At first, the icon for image upload is confusing: 
  * Is uploading image required? 
  * Do you have to upload the image from your phone?
- Adding exercise to workout is complex if you don't know how the application works;
- The user wants to confirm adding exercise to workout and accidentally clicks 'add exercise' again;
- Add exercise button should contrast out of exercise category buttons;
- In some cases there's no error message;
- The user is confused when nothing happens on save. As a result he/she/it starts scrolling to see where the problem lies;
- Could add exercises with weights and duration values as 0;
- Allows for too long inputs, text starts overflowing;
- In some cases makes copies of workout.

### 3. Customize a workout for everyone else to also experience

#### Pros
- The edit button is easily noticeable.

#### Cons
- Editing is complex without knowing how the application works;
- A lot of scrolling until finding the save button;
- A huge security risk as a bot could fill the database.

### 4. Exercise view

#### Pros
- Two test users really liked the concept of saving training progress
on the go during workout
