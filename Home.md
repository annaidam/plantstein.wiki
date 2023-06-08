# plant stein - Group 11

![](https://github.com/annaidam/plantstein/blob/4f35bafb28ef144a0d68b6a8db01eca67d329f62/logo.png)

## Project description

This project will help people take care of their plants by monitoring the temperature, light and humidity in the room where the plant is and the moisture of the soil. The project will remind people when they should water their plants or change other conditions, which will help them achieve the conditions perfect for the plant.

## Disclaimers

- Make sure to check out the other wiki pages using the {+ sidebar on the right side +}, if you're viewing this on GitLab.

- Milestones are assigned using GitLab's milestone feature, **not** by using labels.

## {+ What makes our project different from the others? +}

### Using a backend
From a feature point-of-view:
- **Everyone in the same household can use the same plant stein system**: If another family member edits a plant, the same change also appears on my phone. This would also be possible over MQTT, but storing all the data on the server makes this easier than endless peer-to-peer syncing.
- **More computing power**: We have a lot of data, and computing the averages of those for the statistics could become a problem for some phones. Lucky for us, we can simply do that on the server.
- **Scales well**: Our project cannot only be used for monitoring a single plant, but by using a backend we could process whole greenhouses.

From a developing point-of-view:
- **Less responsibilities for the frontend**: Instead of worrying about the state management of the app and saving and managing all the plant, room, sensor data etc., the frontend can do API calls to the backend. This makes team work easier, as we can split up work better. If we all had started coding on the frontend at the same time, it could have easily become a mess.

### Proper CI with automated API testing
- Checks if Flutter build succeeds
- Checks if server build succeeds
- Runs API tests using newman (the postman cli) against the server, generates reports and publishes them as CI job artifacts, so that GitLab can access the test results and can show how many tests have passed.

### Good-looking UI
- Not only does our UI look good, we also have amazingly looking self-created image assets.

### Effective UX
- Our focus on user experience, by conducting usability tests and making appropriate changes based on feedback of potential users, has made our app more competent and appealing.

### Ideas for further development
- Dark mode
- Different transitions between the screens
- Achievements/rewards
- Support for more languages
- User profiles
- Forum for plant owners
- Auto recognition of a plant's species
- Bigger plant catalog (from a real database, but we couldn't find any)
- Settings (control notifications)
- Pop-ups 