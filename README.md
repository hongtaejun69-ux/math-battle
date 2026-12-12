Formula Duel — README
1. Project Introduction
**Formula Duel** is a browser-based math competition game that runs from a single HTML file.
- The game screen is rendered using Canvas 2D.
- Supports PC keyboard and mouse as well as mobile touch operation.
- In addition to regular matches, it offers various menus such as leagues, team battles, matchmaking, gacha, and online matches.
- Provides account, ranking, and online-related features using Supabase.
2. Run and Access
The main game file is index(1).This is HTML. It runs in the latest browser without any separate build process.
1. Open the file in Chrome or Edge.
2. Select the desired game mode on the home screen.
3. Use the online features while connected to the internet.
If you want others to use it as well, just deploy the HTML file to a web hosting service and share the deployed URL. All users use the game page linked to the same Supabase project.
3. Game Modes and Menu
Menu Description
Basic Math Battle in Normal Mode
A match using All-Star characters in the All-Star game
All-Star vs. Formula: A Showdown Between the All-Stars and Formula Characters
League mode schedule and the league in which the season is held
2VS2 mode: battles with teams of two players each
Enter a character created by combining combination mode formulas
Gacha Mode: a mode for drawing characters
Find an online opponent, create a room, and join an online match
All-Star Online Battle All-Star Online Battle Menu
Check formula encyclopedia formula character information
Check email for your account
My Page Personal Information Check
Cinematic / All-Star Cinematic Director's Menu
Narrative Story Menu
Settings Game Environment Settings
Association Office / Association My Page / Association Creation and Management
All-Star Balance Related Menus


4. PC Operation Instructions
These are the guidelines displayed on the standard match screen.
Key / Input Function
W / A / S / D or arrow keys to move
Mouse aim
Q or Left Mouse Click Basic Skill
E, Right-Click or Space Ultimate
R Parabola Shield / Log Compression
X-identifier unique gadget
F shootdown missile
Turn T relay on / off
Turn V League voice on/off
Turn G Ateam on / off


The ultimate is designed to fill the gauge by hitting the opponent. Some features may vary depending on the mode or character.
5. Mobile Controls
The game includes a mobile touch-operated UI.
- Drag the left side of the screen to move using the virtual joystick.
- Touch or drag the right side of the screen to aim in that direction and fire your basic skill.
- Button inputs that do not require direct touch aiming are guided to automatically aim at the opponent.
- You can adjust the size of the mobile control buttons in the settings.
6. Settings and Saved Data
The game uses the browser's localStorage. The main storage items identified in the code are as follows.
- fd:local — Local game progress
- fd:guest — Guest-related data
- fd:preferences — Set BGM, sound effects, and touch button size
- fd_tok, fd_nick — online login token and nickname
Deleting your browser data or site storage may cause your local progress information and login status to disappear. Local saved data does not auto-sync with other browsers or devices.
7. Supabase Online Features
The game is connected to the Supabase project and uses its online features via REST RPC.

RPC function called in the code:
- 계정·기록: log_out, submit_score, get_leaderboard
- 일일 랭킹: submit_daily_score, get_daily_leaderboard
- 온라인 대전: get_online_board, get_online_rating, online_report
- 칭호: get_my_titles, get_public_titles, equip_my_title
- 메일함: get_mailbox, claim_mail
- Suggestion box: submit_wish
- 온라인 통계: record_online_formula_stats, record_online_title_result
- 관리자 전체 메일: admin_list_global_mail, admin_send_global_mail, admin_close_global_mail
The database configuration and SQL setup are complete. Users simply access the deployed game page and use it without needing to execute any SQL.

When all users access the same page linked to a Supabase project, the account, ranking, and online data stored on the server are shared. However, local progress information and settings stored in the browser's localStorage are saved separately for each browser.
8. Administrator Functions
The game includes an admin menu and admin features. The admin menu provides administrator functions, such as managing all emails.

Administrator accounts and permissions are managed through the game's server-side settings. Do not share your administrator password or secret key with anyone else.
9. Deployment and Multi-User Access
1. index(1).Deploy the HTML to a web hosting service.
2. Share the deployed game page URL with other users.
3. Each user logs in with their own account to use the game.
4. Use server-based features such as online battles, rankings, and the mailbox.
It uses the server data of the same Supabase project even when accessed from different browsers or devices. However, local progress information and settings stored in the browser are managed separately for each device.
10. Problem Solving
- Online functionality is not working: Check your internet connection and the error messages in the browser console.
- Login problem occurred: Please refresh the page and try logging in again.
- Rankings are not updating immediately: Refresh the page and check the rankings again.
- Different progress information across devices: distinguish and verify online data stored on the server from local progress information stored in the browser.
- Mobile controls are inconvenient: Adjust the touch button size in the game settings.
11. Document Information
This README is index(1).It was created based on the game menu, control instructions, save options, and Supabase's online features included in the HTML.
