<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/kaltu/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/kaltu/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	white-space:normal;}
.xl66
	{vertical-align:middle;
	white-space:normal;}
.xl67
	{font-weight:700;
	text-align:center;
	vertical-align:middle;}
.xl68
	{text-align:center;
	vertical-align:middle;
	white-space:normal;}
.xl69
	{text-align:center;}
.xl70
	{white-space:normal;}
.xl71
	{vertical-align:middle;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl72
	{background:white;
	mso-pattern:black none;}
.xl73
	{text-align:center;
	vertical-align:middle;
	background:#CC0000;
	mso-pattern:black none;
	white-space:normal;}
.xl74
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	background:#CC0000;
	mso-pattern:black none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Test Case   ID | Title | Related Requirement(s) | Preconditions | Test Steps | Expected Result | Test Type | Test Result | Comment
-- | -- | -- | -- | -- | -- | -- | -- | --
TC-UM-01 | Register user with   unique username and password | The system shall allow   new users to register with a unique username and password | User does not exist in   the system | 1. Navigate to the   registration page2. Enter a username that does not exist in the system3.   Enter a valid password meeting password rules4. Submit the registration form | User account is   created successfully and registration confirmation is shown | Functional | Pass |  
TC-UM-02 | Prevent registration   with duplicate username | The system shall   prevent duplicate usernames during registration | A user with the same   username already exists | 1. Navigate to the   registration page2. Enter an existing username3. Enter a valid password4.   Submit the registration form | Registration is   rejected and an error message indicating duplicate username is displayed | Negative | pass |  
TC-UM-03 | Verify user credentials   during login | The system shall verify   user credentials during login | User exists and email   is verified | 1. Navigate to the   login page2. Enter a valid registered username3. Enter the correct password4.   Click the login button | User is authenticated   and redirected to the main application page | Functional | pass |  
TC-UM-04 | Reject login with   incorrect password | The system shall verify   user credentials during login | User exists | 1. Navigate to the   login page2. Enter a valid registered username3. Enter an incorrect   password4. Click the login button | Login is rejected and   an invalid credentials error message is shown | Negative | Pass |  
TC-UM-05 | Issue JWT token on   successful login | The system shall   authenticate users using JWT-based tokens | User exists and email   is verified | 1. Log in with valid   username and password2. Observe the authentication response (network or   storage)3. Check returned authentication data | A valid JWT access   token is issued and stored for session use | Security | Pass |  
TC-UM-06 | Allow user to edit   profile information | The system shall allow   users to edit their profile information (bio, skills, interests, and profile   picture) | User is logged in | 1. Navigate to the   profile settings page2. Modify bio text3. Update skills and interests   fields4. Upload or change profile picture5. Save changes | Profile updates are   saved successfully | Functional | pass |  
TC-UM-07 | Display updated profile   information | The system shall allow   users to edit their profile information | User has updated   profile data | 1. Navigate to the   user’s own profile page2. Review displayed profile details | Updated bio, skills,   interests, and profile picture are displayed correctly | UI | pass |  
TC-UM-08 | View another user’s   public profile | The system shall allow   users to view other users’ public profiles | At least two users   exist | 1. Navigate to a post   2. Select another user’s profile | The selected user’s   public profile information is displayed | Functional | pass |  
TC-UM-09 | Restrict editing of   other users’ profiles | The system shall allow   users to edit their profile information | User is logged in | 1. Access another   user’s profile page2. Attempt to edit profile fields | Edit controls are not   available or action is denied | Security | pass |  
TC-UM-10 | Delete own user account | The system shall allow   users to delete or deactivate their accounts | User is logged in | 1. Navigate to   account settings2. Select the delete or deactivate account option3. Confirm   the action | User account is   deleted or deactivated successfully | Functional | Fail | delete account not implemented
TC-UM-11 | Prevent access after   account deactivation | The system shall allow   users to delete or deactivate their accounts | User account is   deactivated | 1. Navigate to login   page2. Enter credentials of deactivated account3. Attempt login | Login is rejected and   access is denied | Security | Fail | delete account not implemented
TC-UM-12 | Allow admin to view all   registered users | The system shall allow   administrators to view and manage all registered users | Admin user is logged in | 1. Log in as   administrator2. Navigate to admin user management page | List of all   registered users is displayed | Functional | Fail | Admin user not   implemented but there is admin panel
TC-UM-13 | Allow admin to manage   user accounts | The system shall allow   administrators to view and manage all registered users | Admin user is logged in | 1. Log in as   administrator2. Select a user from the user list3. Modify user details or   status4. Save changes | User account changes   are successfully applied | Functional | Fail | Admin user not   implemented but there is admin panel
TC-UM-14 | Display user ratings on   profile | The system shall store   and publicly display user ratings and feedback on user profiles | User has received   ratings | 1. Navigate to a   user’s public profile2. Locate ratings section | User ratings and   feedback are visible | Functional | Fail | Rating not   implemented
TC-UM-15 | Display earned badges   on profile | The system shall allow   users to view and track their earned badges on their profiles | User has earned badges | 1. Navigate to the   user’s profile page2. Locate badges section | Earned badges are   displayed correctly | Functional | Fail | Badges not   implemented
TC-UM-16 | Allow rating only after   completed handshake | The system shall only   allow users to rate each other after a handshake is fully completed | A handshake between two   users is completed | 1. Navigate to   completed handshake details2. Open rating interface3. Submit rating and   feedback | Rating is accepted   and saved | Functional | Fail | Rating not   implemented
TC-UM-17 | Prevent rating without   completed handshake | The system shall only   allow users to rate each other after a handshake is fully completed | No completed handshake   exists | 1. Navigate to a user   profile or rating interface2. Attempt to submit a rating | Rating submission is   rejected with an appropriate message | Negative | Fail | Rating not   implemented
USER EMAIL &   VERIFICATION |   |   |  
TC-EMAIL-01 | Register user with   valid and unique email address | The system shall   require users to register with a unique and valid email address | User does not exist | 1. Navigate to the   registration page2. Enter a unique username3. Enter a valid email address   format4. Enter a valid password5. Submit the registration form | User registration is   successful | Functional | Pass |  
TC-EMAIL-02 | Prevent registration   with duplicate email | The system shall   prevent duplicate email addresses during registration | A user with the same   email already exists | 1. Navigate to the   registration page2. Enter an email already used by another user3. Enter valid   remaining fields4. Submit the registration form | Registration is   rejected with a duplicate email error message | Negative | Pass |  
TC-EMAIL-03 | Send verification email   after successful registration | The system shall send a   verification email containing a secure, time-limited activation token to   newly registered users | User registration   completed | 1. Complete user   registration2. Monitor email inbox or mail logs | Verification email   containing activation link is sent | Functional | Pass |  
TC-EMAIL-04 | Display email   activation instruction after registration | After registration, the   system shall display a “Check your email to activate your account”   confirmation message | User just registered | 1. Complete   registration process2. Observe post-registration screen | Activation   instruction message is displayed | UI | Pass |  
TC-EMAIL-05 | Prevent login before   email verification | The system shall   prevent unverified users from logging in until their email has been   successfully activated | User is registered but   email is not verified | 1. Navigate to login   page2. Enter valid username and password3. Click login | Login is rejected and   verification warning is shown | Security | Pass |  
TC-EMAIL-06 | Activate user account   using valid token | The system shall   provide an endpoint for email verification using a token-based activation   link | User received a valid   activation email | 1. Open the   activation link from email2. Allow activation request to be processed | User email is   verified and activation succeeds | Functional | Pass |  
TC-EMAIL-07 | Store email   verification status after activation | The system shall store   an “email_verified” status flag for each user in the database | User activates email   successfully | 1. Activate account   via verification link2. Inspect user record in database or admin panel | email_verified flag   is set to true | Functional | Pass |  
TC-EMAIL-10 | Allow user to request   resend verification email | The system shall allow   users to request a new verification email if the token has expired or was not   received | User is registered and   unverified | 1. Navigate to resend   verification option2. Submit resend request | New verification   email is sent | Functional | Pass |  
TC-EMAIL-11 | Prevent login after   resend but before verification | The system shall   prevent unverified users from logging in until their email has been   successfully activated | User requested resend   but is still unverified | 1. Attempt to log in   with valid bu not registered credentials | Login is rejected | Security | Pass |  
TC-EMAIL-12 | Display success message   after email verification | The system shall notify   users upon successful verification of their email address | User activates account | 1. Open valid   activation link2. Observe activation result | Success message   confirming verification is displayed | UI | Pass |  
TC-EMAIL-13 | Display error message   for invalid activation attempt | The system shall   display appropriate success or error messages when a user attempts to verify   their email | Activation attempt   fails | 1. Open invalid or   expired activation link | Appropriate error   message is displayed | UI | Pass |  
TC-EMAIL-15 | Reset password via   email | The system shall allow   users to reset their passwords via email | User account exists | 1. Navigate to   password reset page2. Enter registered email address3. Open password reset   email4. Set new password | Password is reset   successfully | Functional | Pass |  
Post   Management |   |   |  
TC-PM-01 | Create a new offer post   with valid data | The system shall allow   users to create new posts for offers | User is logged in | 1. Navigate to Create   Offer page2. Enter a title3. Enter a description4. Select at least one   semantic tag5. Set location data6. Submit the form | Offer post is created   successfully | Functional | Pass |  
TC-PM-02 | Create a new request   post with valid data | The system shall allow   users to create new posts for needs | User is logged in | 1. Navigate to Create   Request page2. Enter title, description, tag, and location3. Submit the form | Request post is   created successfully | Functional | Pass |  
TC-PM-04 | Require title,   description, and tag fields | The system shall   require a title, description, and semantic tag | User is logged in | 1. Navigate to Create   Offer page2. Leave one required field empty3. Submit the form | Validation error is   displayed | Negative | Fail | it says "lütfen   bu alanı doldurun". It shall be English     It says something went wrong when there is no location entered. It shall   point out what is missing
TC-PM-05 | Prevent submission of   empty or duplicate posts | The system shall   prevent empty or duplicate posts from being submitted | Similar post already   exists | 1. Attempt to submit   a post identical to an existing one | Submission is   rejected | Negative | Fail | Can be created.
TC-PM-06 | Add fuzzy location data   to post | The system shall allow   users to add fuzzy location data to their posts | User is logged in | 1. Create a post2.   Observe map marker placement | Location is shown   fuzzily, not exact | Functional | Pass | Can be improved.
TC-PM-07 | Display posts on   interactive service map | The system shall   display all posts on the interactive service map | At least one post   exists | 1. Navigate to   Service Map page | All active posts are   visible on the map | UI | Pass |  
TC-PM-08 | Edit own post   successfully | The system shall allow   users to edit their own posts | User owns an existing   post | 1. Navigate to own   post2. Click Edit3. Modify fields4. Save changes | Post updates are   saved | Functional | Pass |  
TC-PM-09 | Prevent editing another   user’s post | Only post owner can   edit posts | User is logged in but   does not own the post | 1. Navigate to   another user’s post2. Attempt to edit | Edit option is not   available or denied | Security | Pass |  
TC-PM-10 | Delete own post without   active handshake | The system shall allow   users to delete their own posts | User owns a post   without handshake | 1. Navigate to own   post2. Click Delete3. Confirm deletion | Post is removed or   marked inactive | Functional | Pass |  
TC-PM-11 | Prevent deletion of   post with active handshake | The system shall   prevent deletion of posts that have an active handshake | Post has active   handshake | 1. Attempt to delete   someone else's the post | Deletion is blocked   with warning | Negative | Pass |  
TC-PM-12 | Allow admin to remove   inappropriate posts | The system shall allow   administrators to remove or hide inappropriate posts | Admin is logged in | 1. Log in as admin2.   Navigate to post list3. Remove or hide a post | Post is removed or   hidden successfully | Functional | Fail | No admin type account
TC-PM-13 | Display owner-specific   controls on own posts | Owner-specific controls   shall be shown only to post owner | User owns a post | 1. View own post in   listings | Edit/Delete/Manage   Handshake controls are visible | UI | Pass |  
TC-PM-14 | Hide owner controls on   others’ posts | Owner-specific controls   shown only to owner | User views another   user’s post | 1. View post owned by   another user | Owner-specific   controls are not visible | UI | Pass |  
TC-PM-15 | Specify available time   slots when creating post | The system shall allow   users to specify available time slots | User is logged in | 1. Create a post2.   Set available time slots3. Submit | Time slots are saved   and displayed | Functional | Pass |  
TC-PM-16 | Filter posts by   category or tag | The system shall allow   users to filter posts by category or tag | Multiple posts exist | 1. Navigate to   listings or map2. Apply category or tag filter | Only matching posts   are shown | Functional | Pass |  
TC-PM-17 | Filter posts by   distance | The system shall allow   users to filter posts by distance | Location access granted | 1. Navigate to map2.   Adjust distance slider | Posts outside   selected range are hidden | Functional | Fail | Still there
TC-PM-18 | Rename navigation item   to “Offers & Requests” | The system shall rename   “Offers & Needs” | Application is loaded | 1. View navigation   bar | Navigation item   displays “Offers & Requests” | UI | Pass |  
TC-PM-20 | Mark post inactive   after successful handshake | Completed posts shall   be inactive | Handshake is completed | 1. Complete   handshake2. View post | Post is hidden from   active listings | Functional | Pass |  
TC-PM-21 | Set max participant   count for offers | Offer creators can set   max participants | User is creating an   offer | 1. Create an offer2.   Set max participant count3. Submit | Participant limit is   saved | Functional | Pass |  
TC-PM-22 | Do not allow   participant limit for requests | Participant limit not   allowed for requests | User is creating a   request | 1. Navigate to Create   Request page | No participant limit   option is shown | UI | Pass |  
TC-PM-23 | Display remaining   participant slots | Remaining slots shall   be displayed | Offer has participants | 1. View offer details | Remaining participant   count is visible | UI | Pass |  
Map |   |   |  
TC-MAP-01 | Display all active   offers and requests on the map | The system shall   display all active offers and needs on an interactive map | At least one active   post exists | 1. Navigate to the   Service Map page2. Wait for the map to load3. Observe map markers | All active offers and   requests are displayed as markers | Functional | Pass |  
TC-MAP-02 | Hide completed or   inactive posts from map | The system shall   display all active offers and needs | Some posts are   completed or cancelled | 1. Navigate to the   Service Map page2. Observe all visible markers3. Compare with active post   list | Completed or inactive   posts are not shown on the map | Functional | Pass |  
TC-MAP-03 | Display fuzzy location   for posts | The system shall   represent each post as a fuzzy location on the map | Posts with location   data exist | 1. Open Service Map2.   Zoom in on a post marker3. Observe marker accuracy | Marker does not   reveal exact post location | Privacy | pass |  
TC-MAP-04 | Use different icons or   colors for offers and requests | The system shall use   different icons or colors to distinguish offers and needs | Both offers and   requests exist | 1. Navigate to   Service Map2. Identify multiple markers3. Compare visual styles | Offers and requests   are visually distinguishable | UI | pass |  
TC-MAP-05 | View post details by   clicking map marker | The system shall allow   users to click an icon to view post details | Map markers are visible | 1. Click on a post   marker2. Wait for details popup or panel3. Review displayed information | Post details are   displayed correctly | Functional | pass |  
TC-MAP-06 | Filter map markers by   tag | The system shall allow   users to filter map markers by tag | Multiple tagged posts   exist | 1. Navigate to   Service Map2. Select a tag filter3. Apply the filter | Only posts with the   selected tag are shown | Functional | pass |  
TC-MAP-07 | Filter map markers by   category | The system shall allow   users to filter map markers by category | Offers and requests   exist | 1. Navigate to   Service Map2. Select a category filter (Offer / Request)3. Apply filter | Only selected   category posts are displayed | Functional | Pass |  
TC-MAP-08 | Filter map markers by   distance from user location | The system shall   provide a distance slider on the map | User location   permission granted | 1. Navigate to   Service Map2. Adjust distance slider3. Observe marker updates | Markers outside   selected distance are hidden | Functional | Pass |  
TC-MAP-10 | Update map markers   dynamically when filters change | The system shall update   all map markers dynamically when filters change | Filters are available | 1. Apply a map   filter2. Change filter values3. Observe marker updates | Map updates   immediately without page reload | UI | Pass |  
TC-MAP-11 | Support zooming and   panning interactions | The system shall   support zooming and panning interactions | Map is loaded | 1. Zoom in on the   map2. Pan to a different area3. Zoom out | Map responds smoothly   to interactions | UI | Pass |  
TC-MAP-12 | Automatically update   map when new post is created | The system shall   automatically update the map when new posts are created | Map page is open | 1. Open Service Map2.   Create a new post in another tab3. Return to map | New post marker   appears on the map | Functional | Pass |  
TC-MAP-13 | Automatically update   map when post is removed | The system shall   automatically update the map when posts are removed | Existing post is   visible | 1. Open Service Map2.   Delete or complete a post3. Observe map markers | Removed post no   longer appears | Functional | Pass |  
Handshake   and Interaction |   |   |  
TC-HS-01 | Send handshake request   to a post | The system shall allow   a user to send a handshake request | User is logged in, post   exists | 1. Navigate to a   public offer or request2. Click “Send Handshake”3. Confirm the action | Handshake request is   sent successfully | Functional | Pass |  
TC-HS-03 | Accept handshake   request | The system shall allow   the recipient to accept a handshake request | Pending handshake   exists | 1. Log in as post   owner2. Open handshake request3. Click “Accept” | Handshake is accepted | Functional | Pass |  
TC-HS-04 | Decline handshake   request | The system shall allow   the recipient to decline a handshake request | Pending handshake   exists | 1. Log in as post   owner2. Open handshake request3. Click “Decline” | Handshake is declined   and requester is notified | Functional | Pass |  
TC-HS-05 | Mark post as in   progress after acceptance | The system shall mark a   post as “in progress” once a handshake is accepted | Handshake accepted | 1. Accept a   handshake2. Navigate to post details3. Observe post status | Post status changes   to “In Progress” | Functional | Pass |  
TC-HS-06 | Hide post from public   listings after acceptance | Once a handshake is   accepted, the post should be hidden from public listings | Handshake accepted | 1. Accept handshake2.   Navigate to public listings3. Search for the post | Post is no longer   visible publicly | Functional | Fail | Still on listings   when accepted
TC-HS-07 | Prevent multiple   handshakes after acceptance | No other user should   initiate handshake after acceptance | Handshake accepted | 1. Log in as a third   user2. Navigate to the same post3. Attempt to send handshake | Handshake action is   blocked | Security | Pass |  
TC-HS-08 | Display public Q&A   before handshake | The system shall   display pre-handshake questions publicly | Post exists, no   handshake yet | 1. Navigate to post   details2. View Q&A section3. Read existing questions | Q&A is visible to   all users | Functional | Pass |  
TC-HS-09 | Prevent users from   asking questions on own post | The system shall not   allow users to ask questions on their own posts | User owns the post | 1. Navigate to own   post2. Locate question input3. Attempt to submit a question | Question submission   is blocked | Security | Pass |  
TC-HS-10 | Allow users to ask   questions on others’ posts | The system shall allow   users to ask questions | User is logged in, not   post owner | 1. Navigate to   another user’s post2. Enter a question3. Submit | Question is posted   publicly | Functional | Pass |  
TC-HS-11 | Allow post owner to   answer questions publicly | The system shall allow   post owners to publicly answer questions | Question exists | 1. Log in as post   owner2. Navigate to Q&A section3. Submit an answer | Answer is visible   publicly | Functional | Pass |  
TC-HS-12 | Switch Q&A   visibility to private after handshake | After handshake,   Q&A visible only to participants | Handshake accepted | 1. Accept handshake2.   Open post Q&A as owner or partner3. Open Q&A as third user | Only owner and   partner can view Q&A | Privacy | Pass |  
TC-HS-13 | Create private   conversation after handshake | The system shall   automatically create a private conversation channel | Handshake accepted | 1. Accept handshake2.   Navigate to messages3. Open conversation | Private chat is   created | Functional | Pass |  
TC-HS-14 | Restrict private chat   access | Only post owner and   accepted partner may access chat | Handshake accepted | 1. Log in as   unrelated user2. Attempt to access conversation3. Observe result | Access is denied | Security | Pass |  
TC-HS-15 | Send message in private   chat | The system shall allow   users to send direct messages | Private chat exists | 1. Open private   chat2. Type a message3. Send message | Message is delivered | Functional | Pass |  
TC-HS-16 | Load conversation   history | The system shall load   conversation messages | Messages exist | 1. Open private   chat2. Scroll conversation3. Review messages | Full message history   is displayed | Functional | Pass |  
TC-HS-17 | Automatically scroll to   latest message | Auto-scroll to latest   message | Conversation has many   messages | 1. Open private   chat2. Send or receive new message3. Observe scroll behavior | View scrolls to   latest message | UI | Pass |  
TC-HS-19 | Prevent duplicate   completion confirmation | Prevent double   confirmation | User already confirmed | 1. Confirm completion   once2. Attempt to confirm again3. Observe response | Second confirmation   is rejected | Negative | Pass |  
TC-HS-21 | Support multiple   participants for offers | Multi-participant   offers supported | Offer has participant   limit >1 | 1. Create   multi-participant offer2. Accept multiple handshakes3. Observe participants   list | Multiple participants   are associated | Functional | Pass |  
TC-HS-22 | Prevent exceeding   participant limit | Prevent new handshakes   beyond limit | Offer limit reached | 1. Reach participant   limit2. Another user attempts handshake3. Observe response | Handshake is blocked | Security | Pass |  
TC-HS-23 | Restrict requests to   single participant | Requests allow only one   participant | Request post exists | 1. Accept one   handshake2. Another user attempts handshake3. Observe response | Second handshake is   blocked | Functional | Pass |  
Timebank |   |   |  
TC-TB-01 | Initialize new user   with starting Beellar balance | The system shall   initialize every newly registered user with 3 Beellars | New user registers and   verifies email | 1. Complete user   registration2. Verify email3. Open Timebank tab | Initial balance is   displayed as 3 Beellars | Functional | Pass |  
TC-TB-02 | Display current Beellar   balance | The system shall allow   users to view their current Beellar balance | User is logged in | 1. Navigate to   Profile tab2. Observe balance section3. Refresh the page | Current balance is   displayed correctly | UI | Pass |  
TC-TB-03 | Display transaction   history | The system shall record   every credit transaction in a transaction history table | User has transactions | 1. Navigate to   Profile tab2. Scroll to transaction history3. Review entries | Transaction history   is displayed | Functional | Pass |  
TC-TB-04 | Display transaction   details correctly | Transaction history   shall include date, type, related post, amount | User has transactions | 1. Open Profile tab2.   Inspect a transaction row3. Verify fields | All required   transaction fields are shown | Functional | Pass |  
TC-TB-05 | Distinguish earned and   spent transactions | The system shall label   transactions as earned or spent | User has both credits   and debits | 1. Open Profile tab2.   Identify earned transactions3. Identify spent transactions | Earned and spent   transactions are clearly distinguished | UI | Pass |  
TC-TB-06 | Credit provider after   completed handshake | The system shall assign   Beellar credits after handshake completion | Handshake completed | 1. Complete service   handshake2. Navigate to Profile tab3. Check balance | Provider balance   increases by 1 Beellar | Functional | Pass |  
TC-TB-07 | Debit service receiver   after completed handshake | The system shall deduct   Beellar credits from service receiver | Handshake completed | 1. Complete service   handshake2. Navigate to Profile tab3. Check balance | Receiver balance   decreases by 1 Beellar | Functional | Pass |  
TC-TB-08 | Prevent fractional   Beellar transactions | The system shall only   allow whole-hour transactions | Handshake completed | 1. Complete   handshake2. Inspect transaction amount3. Verify amount format | Transaction amount is   an integer (no fractions) | Validation | Pass |  
TC-TB-09 | Prevent negative   Beellar balance | The system shall   prevent transactions causing negative balance | User has insufficient   balance | 1. Attempt handshake   with insufficient balance2. Confirm service completion3. Observe system   response | Transaction is   blocked | Security | Fail | Can be attempted
TC-TB-13 | Filter transaction   history by type | The system shall allow   sorting or filtering by type | Transactions exist | 1. Open Timebank   tab2. Filter by earned or spent3. Observe results | Only selected   transaction type is displayed | Functional | Fail | No filter possible
TC-TB-16 | Debit each participant   in multi-participant offer | Each participant shall   spend one Beellar | Multi-participant offer   completed | 1. Complete offer   with multiple participants2. Open each participant’s Timebank3. Review   balances | Each participant   loses 1 Beellar | Functional | Pass |  
TC-TB-17 | Credit offer owner once   for multi-participant offer | Offer owner earns one   Beellar total | Multi-participant offer   completed | 1. Complete   multi-participant offer that costs 1 Bellar 2. Open offer owner’s Timebank3.   Review balance | Owner gains exactly 1   Beellar | Functional | Pass |  
Forum |   |   |  
TC-CF-07 | Reply to an existing   forum topic | The system shall allow   users to reply to existing topics | Forum topic exists | 1. Navigate to a   forum topic2. Enter reply text3. Submit reply | Reply is posted   successfully | Functional | pass |  
TC-CF-08 | Display timestamps and   usernames in forum | The system shall   display timestamps and usernames | Forum posts exist | 1. Navigate to forum   page2. Open a topic3. Review post metadata | Username and   timestamp are visible | UI | Fail | OfferDetail.js:588   🔍 OfferDetail Auth Debug: Object     OfferDetail.js:588 🔍 OfferDetail Auth Debug: Object     thehivebackend-bnd7k.ondigitalocean.app/api/forum/topics/1/reply/:1   Failed to load resource: the server   responded with a status of 400 ()     thehivebackend-bnd7k.ondigitalocean.app/api/forum/topics/1/reply/:1   Failed to load resource: the server   responded with a status of 400 ()     thehivebackend-bnd7k.ondigitalocean.app/api/forum/topics/1/reply/:1   Failed to load resource: the server   responded with a status of 400 ()     [NEW] Explain Console errors by using Copilot in Edge: click                            to explain an error.              Learn more             Don't show again
TC-CF-09 | View forum topics   without authentication | Forum is public | User is not logged in | 1. Open Forum page2.   Browse topics3. Open a topic | Forum content is   visible | Functional | pass |  



</body>

</html>
