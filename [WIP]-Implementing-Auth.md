(WORK IN PROGRESS)
Using GraphQL Nexus

Assuming the rest of the application is set up

Assuming basic knowledge of GraphQL Nexus

# Summary
You've finished coding the skeleton for your application, but it's missing one thing- authentication. This can be added using JSON Web Tokens and Bcrypt. The basis of this tutorial should be similar for most schema construction frameworks, but we will be using GraphQL Nexus. 

Our application will include allowing a user to log in and register, along with storing and using a token. We will go over creating a payload, creating our JWT secret, and setting up login and signup mutations to properly store authorization headers.

# Backend

### 1. Installing Our Tools 🛠
First thing's first, we'll need to install our tools!
~~~~
yarn add bcrypt
yarn add jsonwebtoken
~~~~
Now you're ready to get started✨

### 2. Creating the Payload 🚚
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

What we're doing here is creating an object type named `userLoginPayload`. We define the type as being able to return the already created `User` field, along with the token that will be generated when the user registers or logs in. 

### 3. Creating our JWT Secret 🗝️
Now we can set up our JWT secret. In our `config.ts` file, the following was added:

~~~~
export default {
  ...
  jwt: {
    JWT_SECRET: 'super-secret',
  },
}
~~~~

### 4. Setting up the Login and Signup Mutations 🚪🚶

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

We can set the type to `UserLoginPayload` to return our `User` and a `token`, and our arguments as the username and password to collect from a form in the frontend. Both of these fields are essential to register, so we set them as required. After this, a resolver is added to the mutations.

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

Here, we're trying to get `User` data. `await context.prisma.users({where: {userName: args.username}` gets our `User` information from the database, storing the information in `password, ...user`. We've separated these values so that the password isn't included in our `user` variable, along with the JSON Web Token data.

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

We use Bcrypt to compare to see if our password values are equal, and store the result (a boolean) in `validpass`. If the passwords match, a JWT is generated using our JWT secret from the config file and `user`. (If we didn't separate the password data beforehand, it would have been returned with the user data and stored in the JWT 😱!) Though at last, we're now returning our payload (the `user` data along with the JWT)!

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

Previously, we queried to see if an email existed. This is relatively the same, only now we are throwing an error if something is returned, because all email addresses should be unique.

~~~~
var hash = bcrypt.hashSync(args.password, 10)

      const { password, ...register } = await context.prisma.createUser({
        userName: args.username,
        email: args.username,
        password: hash,
      })
~~~~

We hash the password passed into the form using bcrypt, passing in the password and the salt length we want to generate. After that, the `createUser` mutation creates a new user using the passed in arguments and newly hashed password.

~~~~
const token = jwt.sign(register, config.jwt.JWT_SECRET)
      return {
        user: register,
        token: token,
      }
~~~~

The payload is generated and returned in the same way as the user login, and our backend authentication is now complete!

# Conclusion
And with that, your authentication is now set up! If you have any questions or suggestions, feel free to reach out at -link here-. 