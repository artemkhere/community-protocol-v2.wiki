## Users
* Each user has an account
* Account has one balance with all the money accumulated there. User can pull out the money from their account any time they want
* Each account can have an indefinite amount of identities
* There is only one identity for the user in each community they participate in
* Users can donate to any community that they are a part of
* 1+ emails (serves as login info)
* 1 password
* 0+ communities
* 0+ bank accounts
* Personal information

## Identities
* One per community
* 0+ personal image
* Name
* What you do


## Coins
* Coins are accumulated daily with a rate of one coin per day
* User can hold up to 30 coins at any given time
* User can receive an indefinite amount of coins / rewards
* Each user can send up to 5 coins to another user every month

## Community
* Each community has an admin
* Admin can invite and kick community participants
* Invitation generates a unique link that is valid for 24 hours and allows one user to join the community
* Admin is responsible for feeding community money every month
* When new community is registered, it requires for the first funding ($10) minimum

## Rewards
* Rewards are calculated and sent monthly by the backend server
* Formula for the calculation: amount of coins sent in the community / monthly dollar balance of that community
* Rewards indicate which community they came from
* Rewards do not show which users they came from

## Heavily guarded values
* Current community coin value
* Current community balance
* Coin balance of each identity
* Reward balance of each user
* User account information



Development:
* Coin aggregation
    * 1 coin a day
    * Up to 30 coins
* Once a day server resolves (look at last 12 hours of timestamps)
    * All receiving coins (look at all the records of coins sent) to hidden
    * All coin generation (add a coin to each active account if less than 30)
* Once a month sever resolves
    * All user money balances
    * All community coins sent
    * All community coins to money. All money / coins sent = value per coin
    * Community coin calculation
* Coin sending limit - no more than 5 coins to a user per month
* Payment gateway
* DB with users most recent interactions that is pushed to the frontend, so they don’t need to hit the backend all the time for an update
* Account vs community identity
* User Account
    * ID
    * Money Balance
    * Password
    * Emails
    * Bank Information relation
    * First Name
    * Last Name
* Community Identity
    * ID
    * Belongs to user ID
    * Name
    * Image
    * Email
    * What do I do
    * Sendable coin balance
        * Hidden
            * Received coin balance
* Community
    * Name
    * Description
    * Participants
    * Monthly money balance
* Transactions
    * Community id
    * From identity id
    * To identity id
    * Timestamp
