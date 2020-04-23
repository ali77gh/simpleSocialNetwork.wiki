# account/signup
make new account (insert on user table)<br>
body: {email,username,password,fullName,bio}
# account/login
get token
body: {username,password}
response: {"x-auth-token"} this should provide for all Apis that needs to 'x-auth-token' in header
# account/logout
# account/editFullName
# account/editBio
# account/editPassword
# account/getAccountInfo/:username
# account/searchByUsername
# account/follow
# account/unfollow
# account/getFollowers
# account/getFollowings
# account/countFollowers
# account/countFollowings