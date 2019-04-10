(WORK IN PROGRESS)
Using GraphQL Nexus
Assuming the rest of the application is set up

# Backend
1. Adjusting the definition of prismafields

`export const User = prismaObjectType({
  name: 'User',
  definition: t => {
    t.prismaFields([*])
  },
})`

The code above allows for every field to be queried for. We don't want anyone querying for our user's passwords, whether they be hashed or not. In this case, we can remove the password field from our User prismaObjectType.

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

2. Setting up the Login and Signup Mutations

User Registration
To set up user registration, 
`export const userRegister = mutationField('userRegister', {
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
})`

2. Using Json Web Tokens