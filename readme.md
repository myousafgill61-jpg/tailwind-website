npm init -y
npm install tailwindcss @tailwindcss/cli
create src folder -> index.html input.css
@import "tailwindcss"; add this line in input.css
paste your code in index.html
npx @tailwindcss/cli -i ./src/input.css -o ./dist/output.css --watch run this command 