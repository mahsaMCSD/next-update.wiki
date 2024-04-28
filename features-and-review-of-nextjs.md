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

