(WORK IN PROGRESS)
Using GraphQL Nexus
Assuming the rest of the application is set up

# Backend
### 1. Adjusting the definition of prismafields

~~~~
export const User = prismaObjectType({
  name: 'User',
  definition: t => {
    t.prismaFields([*])
  },
})
~~~~

The code above allows for every field to be queried for. We don't want anyone querying for our user's passwords, so we can remove the password field and specify what elements are queryable from User.

~~~~
export const User = prismaObjectType({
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
})
~~~~

Now we are only allowing queries for id, userName, email, ownedBooks, and recordingVersions.

### 2. Creating our JWT Secret

### 3. Creating the User Login Payload

### 4. Setting up the Login and Signup Mutations

To set up user registration and login, we can create a new mutation field.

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

We can set the type as UserLoginPayload because (explanation here), and our args as the username and password. Both of these fields are essential to register, so we can set them as required. After this, we can add our resolver fields to our mutations.

~~~~
export const userLogin = mutationField('userLogin', {
  type: UserLoginPayload,
  args: {
    username: stringArg({ required: true }),
    password: stringArg({ required: true }),
  },
  resolve: async (root, args, context, info) => {
    try {
      const { password, ...user } = (await context.prisma.users({
        where: {
          userName: args.username,
        },
      }))[0]
      var validpass = await bcrypt.compareSync(args.password, password)
      if (validpass) {
        const token = jwt.sign(user, config.jwt.JWT_SECRET)
        return {
          user: user,
          token,
        } as any
      }
      return null
    } catch (e) {
      console.log(e)
    }
  },
})
~~~~

We've added our resolver. This is a lot of information to take in, so let's break this up into pieces.

~~~~
const { password, ...user } = (await context.prisma.users({
        where: {
          userName: args.username,
        },
      }))[0]
~~~~

Here, we're trying to get the login of the user. `await context.prisma.users({where: {userName: args.username}` checks to see if a user returns from the database, storing the information in `password, ...user`. As you'll see later, we've separated these values so that the password isn't included in the JSON Web Token data. `...user` is called a spreader, and picks up any of the remaining data that `password` does not. Because we are querying on a field that returns multiple values, we need to specify that we're only interested in the 0th element, so that we do not set `user` equal to an array.

~~~~
var validpass = await bcrypt.compareSync(args.password, password)
      if (validpass) {
        const token = jwt.sign(user, config.jwt.JWT_SECRET)
        return {
          user: user,
          token,
        } as any
      }
      return null
~~~~

Now, we use bcrypt to compare to see if our password values are equal. If the passwords match, a JWT is generated using our JWT secret and data from `user`. Now we can return the `user` data along with the JWT!

The process for creating a user is relatively similar.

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
      } as any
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

Previously, we queried to see if an email existed. This is relatively the same, only now we are throwing an error if something is returned, because we want all of the email addresses used to be unique.

~~~~
var hash = bcrypt.hashSync(args.password, 10)

      const { password, ...register } = await context.prisma.createUser({
        userName: args.username,
        email: args.username,
        password: hash,
      })
~~~~

Now we create a hash using the password passed into the form and bcrypt- 10 is the salt length we want to generate. After that, we use the `createUser` mutation to create a new user using the passed in arguments and the newly hashed password.

~~~~
const token = jwt.sign(register, config.jwt.JWT_SECRET)
      return {
        user: register,
        token: token,
      } as any
~~~~

Finally, we can generate and return a token in the same way as the user login.

### 5. Using Json Web Tokens