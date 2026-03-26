# Real-time Leaderboard

Create a real-time leaderboard system for ranking and scoring.

Project
URL: <a href="https://roadmap.sh/projects/realtime-leaderboard-system">https://roadmap.sh/projects/realtime-leaderboard-system</a>

--- 

This project involves creating a backend system for a real-time leaderboard service. The service will allow users to
compete in various games or activities, track their scores, and view their rankings on a leaderboard. The system will
feature user authentication, score submission, real-time leaderboard updates, and score history tracking. Redis sorted
sets will be used to manage and query the leaderboards efficiently.

## Project Requirements

You are to build an imaginary real-time leaderboard system that ranks users based on their scores in various games or
activities. The system should meet the following requirements:

1. <b>User Authentication</b>: Users should be able to register and log in to the system.

2. <b>Score Submission</b>: Users should be able to submit their scores for different games or activities.

3. <b>Leaderboard Updates</b>: Display a global leaderboard showing the top users across all games.

4. <b>User Rankings</b>: Users should be able to view their rankings on the leaderboard.

5. <b>Top Players Report</b>: Generate reports on the top players for a specific period.

## Tip - Use Redis Sorted Sets

- <b>Leaderboard Storage</b>: Use Redis sorted sets to store and manage leaderboards.

- <b>Real-Time Updates</b>: Utilize Redis sorted sets for efficient real-time updates and queries.

- <b>Rank Queries</b>: Use Redis commands to query user ranks and leaderboard positions.