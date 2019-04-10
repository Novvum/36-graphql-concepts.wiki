(WORK IN PROGRESS)
Using GraphQL Nexus
Assuming the rest of the application is set up

# Backend
### 1. Adjusting the definition of prismafields

`export const User = prismaObjectType({
  name: 'User',
  definition: t => {
    t.prismaFields([*])
  },
})`

The code above allows for every field to be queried for. We don't want anyone querying for our user's passwords, so we can remove the password field and specify what elements are queryable from our User prismaObjectType.

`export const User = prismaObjectType({
  name: 'User',
  definition: t => {
    t.prismaFields([
      'id',
      'userName',
      'email',
      'ownedBooks',
      'recordingVersions',
    ])
  },
})`

Now we are only allowing queries for id, userName, email, ownedBooks, and recordingVersions.

### 2. Creating the User Login Payload

### 3. Setting up the Login and Signup Mutations

To set up user registration and login, we can create a new mutation field.

`export const userLogin = mutationField('userLogin', {
  type: UserLoginPayload,
  args: {
    username: stringArg({ required: true }),
    password: stringArg({ required: true }),
  },
})`

`export const userRegister = mutationField('userRegister', {
  type: UserLoginPayload,
  args: {
    username: stringArg({ required: true }),
    password: stringArg({ required: true }),
  },
})`

We can set the type as UserLoginPayload because (explanation here), and our args as the username and password. Both of these fields are essential to register, so we can set make them required. After this, we can add our resolver fields to our mutations.


2. Using Json Web Tokens