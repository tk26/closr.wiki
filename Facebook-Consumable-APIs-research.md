# Create, Read and Updates on Facebook groups

Note: The API to read members in a group was deprecated in 2018 and is no longer available (Ref https://developers.facebook.com/docs/graph-api/reference/v5.0/group/members)

Although, We can get groups for a user to see if the user belongs to a group or not
https://developers.facebook.com/docs/groups-api/common-uses#getting-groups-for-a-user

And more importantly, we can get a list of users who have granted your app the groups_access_member_info permission. These are group members who have chosen to share their publicly available information with apps installed on the Group.
https://developers.facebook.com/docs/groups-api/common-uses#getting-users-who-share-public-fields

# Graph API

The Graph API is the primary way to get data into and out of the Facebook platform. It’s a network of 
nodes (for ex, Users - https://developers.facebook.com/docs/graph-api/reference/user/ )
edges (how nodes are connected) 
fields (for example, User’s birthday or an email)

Get access tokens for your Facebook Developer Application (Access tokens allow your app to access the Graph API using OAuth 2.0) It is recommended to use Facebook Login SDK to get these access tokens on the go. 
Ref - https://developers.facebook.com/docs/graph-api/using-graph-api

Fun fact - All the APIs are under the Graph API umbrella

# Places API

We could leverage this API to connect the Users in a specific region (or maybe also use it as an additional privacy layer)

Ref - https://developers.facebook.com/docs/places/web/search
https://developers.facebook.com/docs/graph-api/reference/place-information/


# Final Notes - 
Here are some more API references we might need
https://developers.facebook.com/docs/graph-api/reference/friend-list/ 
https://developers.facebook.com/docs/graph-api/reference/event/ - Represents a facebook Event
https://developers.facebook.com/docs/messenger-platform/built-in-nlp - to identify intent, automate some of your replies, route the conversation to a human via livechat, and collect audience data
