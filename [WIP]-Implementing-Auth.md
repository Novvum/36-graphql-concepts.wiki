(WORK IN PROGRESS)
# Summary
You've finished coding the skeleton for your application, but it's missing one thing- authentication. This can be added using JSON Web Tokens and Bcrypt. The basis of this tutorial should be similar for most schema construction frameworks, but we will be using GraphQL Nexus. 

Our application will include allowing a user to log in and register, along with storing and using a token. On the backend, we will go over creating a payload, adding a JWT secret, and setting up login and signup mutations to properly store authorization headers. In the frontend, we'll see how to pass an authorization token into our headers, and set up our queries to get the current logged in user.

# Backend

### 1. Installing Our Tools 🛠
First thing's first, we'll need to install our tools!
~~~~
yarn add bcrypt
yarn add jsonwebtoken
~~~~
Now you're ready to get started✨

### 2. Creating our JWT Secret 🗝️
Now we can set up our JWT secret. In our `config.ts` file, the following was added:

~~~~
export default {
  ...
  jwt: {
    JWT_SECRET: 'super-secret',
  },
}
~~~~

### 3. Creating the Payload 🚚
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

Here, we're trying to get `User` data. `await context.prisma.users({where: {userName: args.username}` gets our `User` information from the database, storing the information in `password, ...user`. We've separated the password so it wont be included in our `user` variable or the JSON Web Token data.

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
        throw new Error('ERROR: Username already used.')
      }
      var hash = bcrypt.hashSync(args.password, 10)

      const { password, ...register } = await context.prisma.createUser({
        userName: args.username,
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
        throw new Error('ERROR: Username already used.')
      }
~~~~

Previously, we queried to see if an username existed. This is relatively the same, only now we are throwing an error if something is returned, because each username should be unique.

~~~~
var hash = bcrypt.hashSync(args.password, 10)

      const { password, ...register } = await context.prisma.createUser({
        userName: args.username,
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

The payload is generated and returned in the same way as the user login.

### 5. Creating a getUser Query 👶
Our user can now log in and register- but now, we want to be able to get their information from any part of the app we want, with as little hassle as possible.

Let's start out by adding the current user to the context.
~~~~
export interface Context {
  prisma: Prisma
  currentUser: User
}

export default async ({ req }) => {
  const currentUser = await getUser(
    req.get('Authorization'),
    config.jwt,
    prisma,
  )
  return {
    prisma,
    currentUser
  }
}
~~~~

Here, we're adding the variable `currentUser` of type `User` to be exported from our `Context`.
Then, with  `req.get('Authorization')`, we grab the token out of the header and return it.

~~~~
t.string('getCurrentUser', {
  resolve: async (root, args, context, info) => {
    return context.prisma.user
  },
})
~~~~

In our queries file, we can create a new query, `getCurrentUser`. This returns the value of what we got in our `Context` function, making it so we can now easily query for whatever user is currently logged in!

# Frontend

### 1. Login and Registration 💎
Now that our backend is complete, we can implement a simple frontend solution using the resolvers we created in the backend.

~~~~
const SIGNUP_MUTATION = gql`
  mutation UserRegister($email: String!, $password: String!) {
    userRegister(username: $email, password: $password) {
      user {
        id
        userName
      }
      token
    }
  }
`;
~~~~

Here is a simple signup mutation that creates a new user when the form is submitted. We are using the `userRegister` function that we created on the backend, and simply passing in an email and password while returning any desired information.

~~~~
<Mutation
    mutation={SIGNUP_MUTATION}
    onCompleted={data => _confirm(data)}
  >
...
</Mutation>
~~~~  

Next, we can add the signup mutation to our `Mutation` component provided by `react-apollo`. When the mutation is completed, we call the function `_confirm`.

~~~~
_confirm = async data => {
  const { token } = data.userLogin;
  this._saveUserData(token);
};

_saveUserData = async token => {
  try {
    await AsyncStorage.setItem(AUTH_TOKEN, token);
  } catch (e) {
    console.log("ERROR: ", e);
  }
};
~~~~

What our `_confirm` function does is take the `data` we were returned from our mutation and extracts the token from it, passing it to `_saveUserData`. This function stores the `token` in `AsyncStorage` (if you're not developing using Native, the token would be stored in `LocalStorage`). 

The process for logging in is extremely similar, we would just swap out our `SIGNUP_MUTATION` with our `LOGIN_MUTATION`. 

### 2. Inserting the token into the header 💯

~~~~
const authLink = setContext(async (_, { headers }) => {
  const token = await AsyncStorage.getItem(AUTH_TOKEN);
  return {
    headers: {
      ...headers,
      authorization: token ? `Bearer ${token}` : ""
    }
  };
});
~~~~
We are using `apollo-link-context`'s `setContext` function to set the headers of our application. We are getting our authorization token from `AsyncStorage` and then storing it in our header.

### 3. Querying for User Info 🙆
Because of all of our hard work, we can query for the user's information anywhere we want in the app- Yep, it's that simple!

~~~~
const GET_USER = gql`
  query getUser {
    viewer {
      id
    }
  }
`;
~~~~


# Conclusion
And with that, your authentication is now set up! We have now created resolvers to return the desired payload, and   can query for the current logged in user anywhere in the application. If you have any questions or suggestions, feel free to reach out at -link here-. 