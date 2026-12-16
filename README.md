

https://ngrok.com/download/windows?utm_source=chatgpt.com

New-Item -ItemType Directory -Path "D:\ngrok" -Force

& "D:\ngrok\ngrok.exe" version

notepad D:\ngrok\ngrok.yml

version: 3
agent:
  authtoken: 3E0BtKeLSWCQbdGCd8E00zKRABj_2gnw4YpN3ENLoJ5UQtqvH
  web_addr: false


  & "D:\ngrok\ngrok.exe" config check --config "D:\ngrok\ngrok.yml"

  cd D:\smart-advisor-final
npm test
npm run typecheck
npm run build
npm start
