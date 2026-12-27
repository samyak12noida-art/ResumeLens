# ResumeLens: step 1 (login)

Needs Node.js 22 and a MongoDB Atlas connection string.
In Atlas, create a database user and allow your IP under Network Access.

Terminal 1:
    cd server
    cp .env.example .env     (Windows: copy .env.example .env)
    # edit .env with your MongoDB string and a long random JWT_SECRET
    npm install
    npm run dev

Terminal 2:
    cd client
    npm install
    npm run dev

Open http://localhost:5173

## Test
1. Create an account, then refresh: you stay signed in.
2. Sign out, then try a wrong password: you see an error.
3. Sign up with the same email again: "already registered".

## Step 2: upload
Run `npm install` in server again, then restart it.
Try a normal PDF (preview appears), a renamed non-PDF, a file over 5 MB and a scanned PDF (each shows an error).

## Step 3: analysis
Add OPENAI_API_KEY and LLM_MODEL to server/.env, run `npm install` in server and restart.

## Step 4: results and history
Restart the server. Upload, open History, and check that a second account cannot see the first account's analyses.

## Step 5: AWS (S3 and Lambda)
Needs the AWS CLI (signed in, not as root) and the AWS SAM CLI. Set a budget alert first.
In Atlas, allow 0.0.0.0/0 under Network Access (student projects only; use a strong password).

    cd server
    npm install
    cd ../aws
    sam build
    sam deploy --guided

Answers: stack name `resumelens`, your region, then your MongoDB string and OpenAI key.
Add a database name to the string (.../resume?...) and use the SAME string in server/.env.
Accept the prompt to let SAM create IAM roles.

Copy the BucketName output into server/.env as S3_BUCKET, set AWS_REGION to the same region,
and restart the server. Upload a PDF. Logs:

    sam logs --stack-name resumelens --tail

To remove everything: empty the bucket, then `sam delete`.
