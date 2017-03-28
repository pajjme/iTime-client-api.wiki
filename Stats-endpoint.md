Front end asks: .../v1/stats?from=XXXX-YY-ZZ&to=XXXX-YY-ZZ  


Front end expects in return: piechart data (as per Andreas), two boolean values stating if there is calendar data for a week before and a week after the currently specified timespan along with the total number of hours of events that have taken place (this because in the future we might want to send multiple sets of piechart data and the frontend does not want to go through each and pick out unique times).

{
 piechart:
 {
  labels: ["Schoolwork","Netflix and chill"],
  data: [300,50]
 },
 last: true,
 first: true,
 total: 350
}

