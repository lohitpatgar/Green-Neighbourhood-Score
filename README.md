# Green Neighbourhood Score — Complete Project ZIP

A responsive, front-end academic project prototype for neighbourhood environmental assessment and community action.

## Included features

### Resident
- Registration and login
- Neighbourhood profile
- Environmental survey and automatic Green Score out of 100
- Category-wise dashboard and improvement suggestions
- Photo-based environmental issue reporting
- Location, date, description and image upload
- Track issue status: Submitted → Under Review → In Progress → Resolved
- Green activities and registration of interest
- Neighbourhood leaderboard
- Green points from verified activities

### Admin
- Demo administrator login
- View residents, open reports and assessed neighbourhoods
- Review issue reports and uploaded photos
- Change complaint status and add admin notes
- View survey results
- Verify activity participation and award points

## Run the project
1. Extract the ZIP file.
2. Open the `Green_Neighbourhood_Score` folder in Visual Studio Code.
3. Open `index.html` directly in a browser, or use the VS Code Live Server extension and click **Go Live**.
4. Register a resident account, or use the demo admin account below.

### Demo admin credentials
- Email: `admin@green.com`
- Password: `Admin@123`

## Suggested demonstration
1. Register a resident.
2. Complete the Green Survey and view the calculated score.
3. Submit an environmental issue with a small image.
4. Log out and log in as admin.
5. Open Report an Issue and update its status.
6. Open Admin Panel and verify a resident's activity registration.
7. Log in as resident again to view the updated report status and points.

### Enhanced activity participation module
- Activity details page with date, time, meeting location, participant limit, materials and instructions
- Resident registration for an activity
- **My Activities** page with registration and progress tracker
- Admin can create and publish activities
- Admin can assign residents to teams, team leaders and specific work
- Residents can upload completion photographs and notes
- Admin can verify completed work and award Green Points once

Activity progress:
Registered → Team Assigned → Submitted for Verification → Completed

## Technology
HTML, CSS and JavaScript. Demo records are saved in browser `localStorage`.

## Important limitations
This is a **front-end demonstration prototype**, not a production-ready multi-user system:
- Data stays in the browser/device used to enter it. Different users/computers do not share data.
- Clearing browser storage can erase project data.
- Passwords are stored in browser storage for demo purposes only.
- Uploaded images are stored in browser storage; limit each image to 2 MB.
- Do not use real personal data or real passwords.

For a real deployment, connect a secure backend (for example Firebase or a server with MySQL), use secure authentication, store photos in protected cloud storage, enforce server-side role permissions and validate all submissions.

## Green Score weightages
- Green cover and tree plantation: 20
- Waste management: 20
- Water conservation: 15
- Cleanliness and sanitation: 15
- Energy conservation: 10
- Biodiversity: 10
- Community participation: 10
- **Total: 100**

The score model is proposed for an academic prototype. Define measurable criteria and verify evidence before using it for formal comparisons.


## Admin activity publishing and completion workflow
1. Log in as admin (`admin@green.com` / `Admin@123`).
2. Open **Admin panel** from the left navigation.
3. Use **Create a green activity** to enter title, date, start/end time, meeting location, participant limit, points, materials, description and instructions.
4. Click **Publish activity**. Residents can view the full details under **Green activities** and join.
5. Residents can see the event date, time and location in **My activities**. Admin can assign team, team leader and individual work.
6. When the event itself is finished, use **Published activities — manage event status** in Admin panel and change it to **Completed**. Residents see this status in Green activities and My activities, and new registrations are closed.
7. Residents upload completion evidence from My activities. Admin verifies it to mark the participant's work Completed and award points.

Note: Event completion and individual work verification are separate. Marking the event Completed does not automatically verify each resident's uploaded work.


## V3 updates
- Admin accounts are restricted to creating and managing activities; they cannot register as participants or access resident activity pages.
- Residents see a live countdown based on the activity date (Today, Tomorrow, or In N days).
- When an admin marks an activity as Completed, residents see a green "✓ Completed" label beside the activity name in the activity list, detail view and My Activities.
- Completed activities are closed to new registrations.


## V4 date display fix
The event date validator/countdown now correctly recognises dates in YYYY-MM-DD format. Published event dates display as a readable date, and the remaining-days countdown is calculated from the entered date.
