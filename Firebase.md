**Firebase** is the backend service used for the TAMUSHPE app. It is the place where all data shared between devices is stored. 

# Firebase Services

On a high level, this is an overview of all of the services we use:

- [Firestore](#Firestore) - Stores JSON text data in different collections.
- [Storage](#Storage) - Stores any blob-data (non-text data).
    - This includes images, video, pdf-files, zip files, backups, etc
- [Functions](#Functions) - Creates API endpoints that can be called from the app.
- [Auth](#Auth) - Handles authentication in the app through email and OAuth.

# Firestore

Firestore is where the majority of app data is stored. This includes user information, committee info, event logs, and anything else that can be stored in a JSON format. JSON files are essentially text representations of Javascript Objects. If you're coming from a python background, these are very similar to dictionaries. The following is an example of a document that might be stored in firestore:

```js
{
    username: "Bob",
    bio: "Hi, my name is Bob. I am a CSCE major planning to graduate in 2027.",
    roles: {
        admin: false,
        reader: true
    },
    interests: ["Study Hours", "Workshop"]
}
```

## Firestore layout

Firestore works with collections, which act similarly to a files system on your computer. If you are given access to the database directly, you may see this in action [here](https://console.firebase.google.com). The following is a visual representation of how the app data is laid out in firestore for the app:

```
committeeVerification
\
 --------------------<Committee Name>
                     \
                      ---------------requests

committees
\
 ---------<Committee Name>

config
\
 -----<config document name>

deleted-events
\
 -------------<event id>
              \
               ---------logs
events
\
 -----<Event ID>
      \
       ---------logs

feedback
\
 -------<Document ID>

links
\
 ----<1, 2, 3, 4, ...>

member-of-the-month
|
\------------------member
 ------------------past-members

memberSHPE
\
 ---------<User ID>

office-hours
\
 -----------<User ID>

restrictions
|
\-----------blacklist
 -----------watchlist

resumeVerification
\
 -----------------<User ID>

resumes
|
\-----------------data
 -----------------status

shirt-sizes
\
 ----------<User ID>

users
\
 ----<User ID>
     |
     \--------event-logs
      --------private
              \
               ------privateInfo
```

## Subcollections

Firestore documents

# Storage

# Functions

# Auth