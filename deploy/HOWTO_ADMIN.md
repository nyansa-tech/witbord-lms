# How To: Admin (people, schools, courses, features)

This guide is for a Witbord **account administrator**. Server, Terraform, and deploys are in [HOWTO_DEVOPS.md](HOWTO_DEVOPS.md).

Sign in at `https://learn.witbord.com/login` with your Witbord ID. Then use **Admin** in the left sidebar.

## How Witbord is organized

There is one root account, **Witbord**, and one database. Schools are **sub-accounts**. People, courses, and permissions stay inside the school you select.

```text
Witbord (root)
├── Universities
│   ├── KNUST                 knust.witbord.com
│   ├── University of Ghana   ug.witbord.com
│   ├── University of Cape Coast
│   ├── Ashesi University
│   └── University of Education, Winneba
├── Senior High Schools
│   └── (region folders)
└── Private Schools
```

Always open the **school** you mean to change, then use that account’s **People**, **Courses**, and **Settings**. Work done on the Witbord root applies to the whole platform.

School login pages can use a vanity host after the school is mapped. See [Add a school](#4-add-a-school).

## 1. Open the right account

1. Click **Admin**.
2. Choose **Witbord** for platform-wide work, or the school name for that school.
3. Use the account menu: **Courses**, **People**, **Sub-Accounts**, **Themes**, **Settings**, and the rest.

If a menu item is missing, your role does not include that permission. Ask a root admin.

## 2. Add a person

Use this to create a login on a school (or on Witbord, if they need root access).

1. **Admin** → the school → **People**.
2. Click **+ People**.
3. Fill in:
   - **Full Name**
   - **Witbord ID** (this is the login; usually the person’s email)
   - **Email**
   - **SIS ID** if the school uses one
4. Leave **Email the user about this account creation** checked so they can set a password.
5. Click **Add User**.

The person appears on that account’s People list. Creating the user does **not** put them in a course. Enroll them next ([section 6](#6-enroll-people-in-a-course)).

If the invitation email never arrives, ask DevOps to check the mail queue in [HOWTO_DEVOPS.md](HOWTO_DEVOPS.md#15-check-the-mail-queue).

To find someone later: **Admin** → the school → **People**, then search.

## 3. Make someone a school admin

A school admin can manage that sub-account. They do not get Witbord root rights unless you add them on the root.

1. Create the person first ([section 2](#2-add-a-person)).
2. **Admin** → the school → **Settings** → **Admins**.
3. Click **+ Account Admins**.
4. Choose the role (usually **Account Admin**).
5. Enter the person’s email or Witbord ID and continue through the confirmation.

Add a Witbord root admin the same way, but start from **Admin** → **Witbord** → **Settings** → **Admins**. Give root admin only to people who operate the whole platform.

## 4. Add a school

Preferred path for Ghana schools: create the school under the right sector, then map a short vanity name.

### In the admin UI

1. **Admin** → **Witbord** → **Sub-Accounts**.
2. Expand **Universities**, **Senior High Schools** → the region, or **Private Schools**.
3. Use **Add subaccount** on that parent and enter the school name.

### With the production rake task (DevOps)

On the server, from `/opt/witbord-lms`:

```bash
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env exec -T \
  -e RAILS_ENV=production \
  -e SCHOOL_NAME='Ghana Communication Technology University' \
  -e PARENT='Universities' \
  web bundle exec rake witbord:add_school
```

SHS example:

```bash
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env exec -T \
  -e RAILS_ENV=production \
  -e SCHOOL_NAME='Achimota School' \
  -e PARENT='Greater Accra Region' \
  web bundle exec rake witbord:add_school
```

Re-seeding the full tree is safe:

```bash
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env exec -T \
  -e RAILS_ENV=production web \
  bundle exec rake witbord:seed_ghana
```

### Give the school its own login host

1. Map the subdomain (DevOps, on the server):

```bash
docker compose -f deploy/docker-compose.prod.yml --env-file deploy/.env exec -T \
  -e RAILS_ENV=production \
  -e SCHOOL_NAME='KNUST' \
  -e SUBDOMAIN=knust \
  web bundle exec rake witbord:set_vanity
```

2. **Admin** → that school → **Themes**. Set the school logo and colors.
3. Open `https://knust.witbord.com/login` and confirm the school theme.
4. `https://learn.witbord.com/login` should still show the Witbord theme.

Wildcard DNS and the origin certificate must already include `*.witbord.com`. Details: [VANITY_DOMAINS.md](VANITY_DOMAINS.md), [GHANA_ROLLOUT.md](GHANA_ROLLOUT.md).

Then add a school admin ([section 3](#3-make-someone-a-school-admin)) so the school can run day to day.

## 5. Create a course

1. **Admin** → the school → **Courses**.
2. Click **+ Course**.
3. Enter **Course Name** and **Reference Code**.
4. Confirm **Subaccount** is the school, and pick an **Enrollment Term**.
5. Click **Add Course**.
6. Open the course and **Publish** it when teachers and students should see it.

Create terms first if the list is empty: **Admin** → **Witbord** → **Terms**. Terms are managed on the root account.

## 6. Enroll people in a course

The person must already exist on the account ([section 2](#2-add-a-person)).

1. Open the course → **People**.
2. Click **+ People** (or **Add People**).
3. Enter the email or Witbord ID.
4. Choose the role: **Student**, **Teacher**, **TA**, **Observer**, or **Designer**.
5. Click **Next**, then **Add Users**.

From the account course list you can also use **Add Users** on that course row.

Students see the course only after it is published and their enrollment is accepted (or auto-accepted, depending on account settings).

## 7. Edit account settings

1. **Admin** → the account → **Settings**.
2. Stay on the **Settings** tab for name, timezone, language, and course defaults.
3. Click **Update Settings** at the bottom.

On the Witbord root, `witbord:setup` already sets the product name to Witbord, timezone `Africa/Accra`, login label **Witbord ID**, and help link **Witbord Help**. Change those only if you intend to rebrand.

Other Settings tabs you will use:

| Tab | Use it to |
|-----|-----------|
| **Admins** | Add or remove account admins |
| **Announcements** | Post account-wide announcements |
| **Reports** | Run account reports |
| **Apps** | Manage LTI / external tools |
| **Feature Options** | Turn features on or off |
| **Quotas** | Storage limits |

## 8. Turn features on or off

1. **Admin** → the account → **Settings** → **Feature Options**.
2. Search for the feature.
3. Set the state:
   - **Enabled** — on for this account
   - **Disabled** — off
   - **Allowed for subaccounts / courses** — child accounts or teachers can choose
4. Confirm the change if the UI asks.

Set platform defaults on **Witbord**. Set school-only behavior on that school, and only when the root flag is **Allowed**.

Course-level features live in the course: **Settings** → **Feature Options**.

Change one flag at a time and check a teacher or student view afterward. Some flags change navigation, grading, or the login experience.

## 9. Brand a school or the root theme

1. **Admin** → the account → **Themes**.
2. Open the current theme or create a new one.
3. Set logo, colors, and login background.
4. Save, then **Apply** the theme.

Root Witbord colors are green (`#006B3F`) with a dark green login background. School vanity login uses that school’s theme only after the subdomain is mapped.

If the live site loses theme CSS after a deploy, that is a DevOps regenerate step, not a Themes edit. See [HOWTO_DEVOPS.md](HOWTO_DEVOPS.md).

## 10. Change permissions for a role

1. **Admin** → the account → **Permissions**.
2. Pick the role (Account Admin, Teacher, Student, and so on).
3. Enable or disable the permission.
4. Wait for the save indicator.

School admins can adjust permissions on their school when the root allows it. Test with a real teacher or student account before a term starts.

## 11. Bulk import people, courses, and enrollments

Use this when a school has a spreadsheet rather than a handful of users.

1. **Admin** → **Witbord** → **SIS Import** (root only).
2. Download the CSV templates from that page if you need the column layout.
3. Upload users, courses, enrollments, and accounts as needed.
4. Confirm the import and watch the status until it finishes.

Put each school in the correct sub-account in the CSV so courses do not land on the Witbord root.

## 12. Act as another user

Use this to reproduce a teacher or student problem.

1. **Admin** → the school → **People**.
2. Open the user.
3. Click **Act as User**.
4. Confirm, then use Witbord as that person.
5. Stop acting as the user when you are done (banner at the top of the page).

Actions you take while acting as the user are recorded as that user. Use this for support, not for grading or posting as someone else.

## 13. Authentication and passwords

- Default login is **Witbord ID** plus password on `https://learn.witbord.com/login`.
- Users who forget a password use **Forgot password** on the login page. That email only sends if SES is working.
- Extra login providers (SAML, Google, and others) are on **Admin** → **Witbord** → **Authentication**. Change these only with DevOps, because a bad provider can lock people out.

To reset a password as admin: open the user from **People**, then use the user’s login / password tools on that profile.

## 14. What to do when something looks wrong

| What you see | What to try |
|--------------|-------------|
| User cannot log in | Confirm the Witbord ID, that the user exists on the right school, and that they finished the invitation email. |
| User logs in but sees no courses | The course is unpublished, or they are not enrolled. Check **People** on the course. |
| School login page has Witbord branding | The vanity host is missing, or the school theme is not applied. |
| Invitation or reset mail never arrives | Ask DevOps to check the mail queue in [HOWTO_DEVOPS.md](HOWTO_DEVOPS.md#15-check-the-mail-queue). |
| Site down or Cloudflare 521 | This is infrastructure. Hand off to [HOWTO_DEVOPS.md](HOWTO_DEVOPS.md). |
| You need SSH, Terraform, or a deploy | That is DevOps work, not an admin UI task. |

## Related guides

- [HOWTO_DEVOPS.md](HOWTO_DEVOPS.md) — SSH, deploys, backups, Terraform
- [GHANA_ROLLOUT.md](GHANA_ROLLOUT.md) — school tree and vanity checklist
- [VANITY_DOMAINS.md](VANITY_DOMAINS.md) — `school.witbord.com` login hosts
- [SMOKE.md](SMOKE.md) — confirm login, mail, and uploads after a change
