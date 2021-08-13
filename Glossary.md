# Glossary

* User - The individual user of the sdk. The process of registering a user is outlined below. 

* Store - An instance of each individual storefront per brand. Each store can be registered with Beam when the API Keys are registered.

* Transaction - Each instance where a user can choose a nonprofit is referred to as a transaction. Each transaction is related to a store as a many-to-one relationship. Each transaction has a unique ID. This will be used to identify each transaction. It’s important to store the ID should the transaction need to be cancelled.

* Nonprofit - Each store supports at most 4 nonprofits. 

* Impact - The Impact of the user on a per-nonprofit basis. This is shown in the integration as a progress bar & percent representing the amount the user has directed towards a tangible goal for the nonprofit. Impact objects are associated with both a User & a Nonprofit. It is recommended to show the impact views within the ‘Rewards’ section of the app.
Community Impact - This refers to the impact of the entire Brand community at each nonprofit. This is represented in the SDK as a progress bar indicating the aggregate amount the community has directed towards the nonprofit, over the goal amount which is associated with the indicated milestone, such as funding a year of school for underserved kids.