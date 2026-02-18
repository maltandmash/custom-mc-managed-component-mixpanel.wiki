Use a `set_user_property` action to set user profile fields on first login/sign-up.

1. Before any `zaraz.track(...)` calls, set a unique user id via `zaraz.set(...)` so `$distinct_id` is available.
2. Send a track event with profile data, for example:

```js
zaraz.track('mp_profile_setup_completed', {
  email: 'info@example.com',
  first_name: 'Jane',
  last_name: 'Doe',
  phone: '+353 86 123 4567',
  created: '2023-10-27T14:30:00Z', // ISO 8601 UTC
  date_of_birth: '1989-01-15T00:00:00Z', // ISO 8601 UTC
  value: 125.0,
  currency: 'EUR',
})
```

3. In Zaraz, create variables for the properties you want to forward.
4. Create a new action:
   - Trigger: the track event containing profile data (for example `mp_profile_setup_completed`)
   - Action type: `Custom`
   - Event name: `set_user_property`
5. Save the action, then add fields:
   - `user-set-action` = `profile-set-once`
   - Map each field to its matching variable value:
     - `$city`
     - `$country_code`
     - `$created`
     - `$date_of_birth`
     - `$distinct_id`
     - `$email`
     - `$first_name`
     - `$last_name`
     - `$phone`
     - `$region`
     - `$timezone`