# Friend Recommendation Engine

## Overview
This project implements a social graph algorithm to suggest new connections to users based on their existing network. It utilizes the "Friends of Friends" logic to identify potential connections that a user shares mutual friends with but is not yet connected to.

## Features
- **Data Loading**: Parses user data from JSON files.
- **Social Graph Construction**: Builds a mapping of users and their direct connections.
- **Recommendation Algorithm**:
    - Identifies mutual friends between users.
    - Ranks suggestions based on the number of mutual connections.
    - Excludes existing friends to ensure relevant suggestions.

## How It Works
1. The system loads user data containing IDs and friend lists.
2. For a target user, it inspects their direct friends.
3. It validates the friends of those direct friends (2nd-degree connections).
4. Unconnected 2nd-degree users are tallied and ranked; those with the highest overlap are recommended.

## Technologies Used
- **Python**: Core logic.
- **JSON**: Data storage format.
- **Pandas/NumPy**: Data manipulation (if applicable).

## Usage
Run the Jupyter Notebook `peopleyoumayknow.ipynb` to see the algorithm in action.
