hw02-profile
JavaScript-ის სავარჯიშო: პროფილის მონაცემები და მათი ტიპები.
რას აკეთებს კოდი
profile.js ინახავს პროფილის ფაქტებს ცვლადებში  შემდეგ კი typeof-ით ამოწმებს და ბეჭდავს, რომელი ტიპისაა თითოეული ცვლადი.

ცვლადები:
- const — მნიშვნელობები, რომლებიც არასდროს იცვლება:
  - firstName — სახელი (string)
  - city — ქალაქი (string)
- let — ფაქტები  რომლებიც შეიძლება შეიცვალოს:
  - age — ასაკი (number)
  - sessionsDone — დასრულებული სესიების რაოდენობა (number)
  - isLoggedIn — მომხმარებელი სისტემაში შესულია თუ არა (boolean)
  - likeJS — JavaScript მოსწონს თუ არა (boolean)
ტიპების შემოწმება
ყოველი ცვლადისთვის console.log-ით იბეჭდება typeof .... შედეგია string, number ან boolean — ასე ვამოწმებთ, რომ ცვლადში სწორი ტიპის მნიშვნელობაა შენახული.
ცვლადების სახელები დაწერილია camelCase კონვენციით: firstName, sessionsDone, isLoggedIn, likeJS.

დაბეჭდილი: 

typeof firstName: string
typeof city: string
typeof age: number
typeof sessionsDone: number
typeof isLoggedIn: boolean
typeof likeJS: boolean
