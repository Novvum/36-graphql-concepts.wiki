(WORK IN PROGRESS)
Using GraphQL Nexus

Assuming the rest of the application is set up

Assuming basic knowledge of GraphQL Nexus

# Summary
You've finished coding the skeleton for your application, but it's missing one thing- authentication. Using JSON Web Tokens and Bcrypt, we can add secure authentication. The basis of this tutorial should be similar for most schema construction frameworks, but we will be using GraphQL Nexus. 

We will allow a user to log in and register, along with storing and using a token. We will go over creating a payload, creating our JWT secret, and setting up our login and signup mutations to properly store the authorization headers.

# Backend

### 1. Installing Our Tools
First thing's first, we need to install all of the tools we'll be using.
~~~~
yarn add bcrypt
yarn add jsonwebtoken
~~~~

If you don't have GraphQL Nexus and would like to install it,
~~~~
yarn add nexus graphql
~~~~

### 2. Creating the Payload
In order for us to properly return the token and user information to the requester, we need to set up a payload.

~~~~
export const UserLoginPayload = objectType({
  name: 'UserLoginPayload',
  definition: t => {
    t.field('user', {
      type: 'User',
    })
    t.string('token')
  },
})
~~~~

What we're doing here is creating an object type named `userLoginPayload`. We define the type as being able to return the already created `User` field, along with a token. 

### 3. Creating our JWT Secret
Now we can set up our JWT secret. In `config.ts`, the following was added:

~~~~
export default {
  ...
  jwt: {
    JWT_SECRET: 'super-secret',
  },
}
~~~~

### 3. Setting up the Login and Signup Mutations

To set up user registration and login, we create a new mutation field.

~~~~
export const userLogin = mutationField('userLogin', {
  type: UserLoginPayload,
  args: {
    username: stringArg({ required: true }),
    password: stringArg({ required: true }),
  },
})

export const userRegister = mutationField('userRegister', {
  type: UserLoginPayload,
  args: {
    username: stringArg({ required: true }),
    password: stringArg({ required: true }),
  },
})
~~~~

The type is set as `UserLoginPayload` because we need to be able to return a `User` and a `token`, and our args as the username and password. Both of these fields are essential to register, so we set them as required. After this, we add a resolver to the mutations.

~~~~
export const userLogin = mutationField('userLogin', {
  type: UserLoginPayload,
  args: {
    username: stringArg({ required: true }),
    password: stringArg({ required: true }),
  },
  resolve: async (root, args, context, info) => {
    try {
      const { password, ...user } = await context.prisma.user({
        where: {
          userName: args.username,
        },
      })
      var validpass = await bcrypt.compareSync(args.password, password)
      if (validpass) {
        const token = jwt.sign(user, config.jwt.JWT_SECRET)
        return {
          user: user,
          token,
        }
      }
      return null
    } catch (e) {
      console.log(e)
    }
  },
})
~~~~

We've added our resolver. This is a lot of information, so let's break it up into pieces.

~~~~
const { password, ...user } = await context.prisma.user({
        where: {
          userName: args.username,
        },
      })
~~~~

Here, we're trying to get `User` data. `await context.prisma.users({where: {userName: args.username}` checks to see if a user returns from the database, storing the information in `password, ...user`. As you'll see later, we've separated these values so that the password isn't included in the JSON Web Token data. `...user` is using a spreader, and picks up any of the remaining `User` data that `password` does not. Because we are querying on a field that returns multiple values in an array, we need to specify that we're only interested in the 0th element (the only element that should return because `userName`s are unique), so that `user` is not set equal to an array.

~~~~
var validpass = await bcrypt.compareSync(args.password, password)
      if (validpass) {
        const token = jwt.sign(user, config.jwt.JWT_SECRET)
        return {
          user: user,
          token,
        }
      }
      return null
~~~~

We use bcrypt to compare to see if our password values are equal. If the passwords match, a JWT is generated using our JWT secret and data from `user`. If we did not remove the password data beforehand, it would have been returned with the user data 😱! Though at last, we're now returning the `user` data along with the JWT!

The process for registration is relatively similar.

~~~~
export const userRegister = mutationField('userRegister', {
  type: UserLoginPayload,
  args: {
    username: stringArg({ required: true }),
    password: stringArg({ required: true }),
  },
  resolve: async (root, args, context) => {
    try {
      const userList = await context.prisma.users({
        where: {
          userName: args.username,
        },
      })
      if (userList[0]) {
        throw new Error('ERROR: Email already used.')
      }
      var hash = bcrypt.hashSync(args.password, 10)

      const { password, ...register } = await context.prisma.createUser({
        userName: args.username,
        email: args.username,
        password: hash,
      })
      const token = jwt.sign(register, config.jwt.JWT_SECRET)
      return {
        user: register,
        token: token,
      }
    } catch (e) {
      console.log(e)
      return null
    }
  },
})
~~~~

Lets break this up again.

~~~~
const userList = await context.prisma.users({
        where: {
          userName: args.username,
        },
      })
      if (userList[0]) {
        throw new Error('ERROR: Email already used.')
      }
~~~~

Previously, we queried to see if an email existed. This is relatively the same, only now we are throwing an error if something is returned, because all of the email addresses should be unique.

~~~~
var hash = bcrypt.hashSync(args.password, 10)

      const { password, ...register } = await context.prisma.createUser({
        userName: args.username,
        email: args.username,
        password: hash,
      })
~~~~

We create a hash using the password passed into the form and bcrypt, passing in the password and the salt length we want to generate. After that, the `createUser` mutation creates a new user using the passed in arguments and newly hashed password.

~~~~
const token = jwt.sign(register, config.jwt.JWT_SECRET)
      return {
        user: register,
        token: token,
      }
~~~~

Finally, we can generate and return a token in the same way as the user login.

# Conclusion
And with that, your authentication is now set up! If you have any questions or suggestions, feel free to reach out at -link here-. 