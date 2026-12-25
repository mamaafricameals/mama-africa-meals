# mama-africa-meals
Mama Africa Meals website

## Owner login

The password is not in this project. It lives in Firebase Authentication, and
Google checks it. `database.rules.json` decides who can read and change data:

- Anyone can see if the store is open, and place a new order.
- Only the owner can read orders, change orders, or open and close the store.

**Never put a password in these files. Everyone can read them.**

### First-time setup

All steps are at https://console.firebase.google.com, in the project
`mama-africa-meals-e5d3e`.

1. **Authentication > Get started > Sign-in method > Email/Password**: turn it on.
2. **Authentication > Users > Add user**: type the owner email and a new
   password. Copy the **User UID** shown in the list.
3. **Realtime Database > Data**: at the top level, add the key `admins`. Inside
   it, add the User UID as the key and `true` as the value.
4. **Realtime Database > Rules**: replace everything with the contents of
   `database.rules.json`, then press **Publish**.

### Change the password

Press "Forgot password?" on the login box, or reset it in
**Authentication > Users**.
