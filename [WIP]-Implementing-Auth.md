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

The code above allows for every field to be queried for. We don't want anyone querying for our user's passwords, so we can remove the password field and specify what elements are queryable from User.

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

We can set the type as UserLoginPayload because (explanation here), and our args as the username and password. Both of these fields are essential to register, so we can set them as required. After this, we can add our resolver fields to our mutations.

`export const userLogin = mutationField('userLogin', {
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
})`
We've added our resolver. This is a lot of information to take in, so let's break this up into pieces.

`const { password, ...user } = (await context.prisma.users({
        where: {
          userName: args.username,
        },
      }))[0]`

Here, we're trying to get the login of the user. `await context.prisma.users({where: {userName: args.username}` checks to see if a user returns from the database, storing the information in `password, ...user`. As you'll see later, we've separated these values so that the password isn't included in the JSON Web Token data. `...user` is called a spreader, and picks up any of the remaining data that `password` does not. Because we are querying on a field that returns multiple values, we need to specify that we're only interested in the 0th element, so that we do not set `user` equal to an array.

`var validpass = await bcrypt.compareSync(args.password, password)
      if (validpass) {
        const token = jwt.sign(user, config.jwt.JWT_SECRET)
        return {
          user: user,
          token,
        } as any
      }
      return null`

Now, we use bcrypt to compare to see if our password values are equal. If the passwords match, a JWT is generated using our JWT secret and data from `user`. Now we can return the `user` data along with the JWT!

2. Using Json Web Tokens