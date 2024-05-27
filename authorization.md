**next ui**

npm i @nextui-org/react framer-motion

add provider.tsx and add Provider inside body of layout.tsx 

tailwind.config-->  "./node_modules/@nextui-org/theme/dist/**/*.{js,ts,jsx,tsx}"

**auth.ts**

check !GITHUB_CLIENT_ID || !GITHUB_CLIENT_SECRET

setup nextauth

for calling callBack func like session we need to have async function and await auth() for example to access session

**session provider**

in provider import sessionProvider from next-auth/react which is react context system and wrapp it around NextUIProvider

then u can use useSession hook in component

**Recommended Initial Design**

1. path helper --> its better to create path helper function

initialize routes---> home() topicShowPage(slug:string) return '/content/topics/${slug}' postShow(slug:string,postId:string) return '/content/topics/${slug}/posts/${}'
2. create routing folders
3. identify where data changes
4. make empty server actions
5. add in comments on what paths u will need to revalidate for each server action

validation with zod
`const createTopicSchema = z.object({
  name: z
    .string()
    .min(3)
    .regex(/[a-z-]/, {
      message: 'Must be lowercase letters or dashes without spaces',
    }),
  description: z.string().min(10),
});`

`const result = createTopicSchema.safeParse({
    name: formData.get('name'),
    description: formData.get('description'),
  });`

safeParse==> "safe" parsing (doesn't throw error if validation fails)
`interface CreateTopicFormState {
    errors: {
        name?: string[];
        description?: string[];
    }
}`

`if (!result.success) {`
        `return {`
           `errors:result.error.flatten().fieldErrors`
        `}`
    `}`