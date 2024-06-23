**Image component** 

***
has this amazing feature that prevent from **layout shifting**

***
absolute import by default

**Deploy with vercel**

npx vercel and in question located is trickly so say ./

**prisma can relate to sqlite**
yarn add prisma

prisma init --datasource-provider sqlite

model Snippet{
id Int @id @default(autoincrement())
title String
code String
}

npx prisma migrate dev for connection to db

add db folser to app

`import {PrismaClient} from "@prisma/client"
export const db = new PrismaClient();

db.snippet.create({
    data:{
        title:'title',
        code:'const abc=()=>{}'
    }
})`

**about serve component**

u can not use hooks in it
can not assign event handler

**about client component  “use Client”** 

u can not import and show server component

we can have server action component inside client component by using **bind**  and form action

 const deleteSnippetAction=actions.deleteSnippet.bind(null,snippet.id)

**validation with server action**
useFormState hook from react-dom

we should send message object with useFormState +formData

`const [formState, action] = useFormState(actions.createSnippet, {message: ""})`

**error handlening**
try catch (err:unknown){
if (err instance of Error){
return {
err.message}
else return {message:"sthwring"}

**what make dynamic route**

dynamic function or refrencing variable

* force-dynamic config in component ==> export const dynamic='force-dynamic'
* fetch with revalidate 0
* dynamic route 

**control catching**
* time base catching with setting revalidate --> really good for some site like comment based ones and there is no need to update page instantly and can we set update catch after 10 to 30 sec
* on-demand --> revalidatePath('/snippet') with route change cache will be dumped and rerender page as scratch
* disable catching --> revalidate=0 or force-dynamic--->when we dont know when data changes or we expect data will change in each req - user expect see uptodate data

**enable catching**

even the path is dynamic by using genericStaticParams we can enable catching

**validation with zod**

zod can get object--> 
`z.object({`
  `name: z`
    `.string()`
    `.min(3)`
    `.regex(/[a-z-]/, {`
      `message: 'Must be lowercase letters or dashes without spaces',`
    `}),`
  `description: z.string().min(10),`
`});`

`export async function createTopic(formState: number, formData: FormData) {`
  `const result = createTopicSchema.safeParse({`
    `name: formData.get('name'),`
    `description: formData.get('description'),`
  `});`
  `if (!result.success) {`
    `console.log(result.error.flatten().fieldErrors);`
  `}`
  `return 10;`
`}`

**loading spinner**

hooks: useFormStatus which can be `const {pending}=useFormStatus`

**add 3 parameter to component**

 const [formState, action] = useFormState(
        actions.createPost.bind(null, slug),
        {
            errors: {},
        }
    );