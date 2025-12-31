# special-music-survey
i created with FreeCodeCamp 
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Survey Form</title>
  </head>
   <h1 id="title">Music Survey</h1>
   <p id="description">This is a fantastic survey of your music personality.</p>
   <form id="survey-form">
     <p>
      <label id="name-label">What is your name?</label>
     <input id="name" type="text" required placeholder="Enter your name">
    </p>
    <p>
     <label id="email-label">What is your email?</label>
     <input id="email" type="email" required placeholder="Enter your email">
    </p>
    <p>
     <label id="number-label">How old are you?</label>
     <input id="number" type="number" placeholder="Age" min="3" max="100">
    </p>
    <p>
     <label id="choice" value="choice" name="emotion">How you feel now?</label>
     <select id="dropdown">
       <option>God</option>
       <option>Brilliant</option>
       <option selected>Excellent</option>
     </select>
    </p>
    <fieldset>
      <legend>What is your most favorite genre?</legend>
      <div>
       <input type="radio" id="rock" value="rock" name="genre" checked>
       <label for="rock">Rock</label>
      </div>
      <div>
        <input type="radio" id="classic" value="classic" name="genre">
        <label for="classic">Classic</label>
      </div>
      <div>
        <input type="radio" id="techno" value="techno" name="genre">
        <label for="techno">Techno</label>
      </div>
    </fieldset>
    <fieldset>
      <legend>What is the Music for you?</legend>
    <div>
      <input type="checkbox" id="choiceA" value="choiceA" name="choice">
      <label for="choiceA">The thing I depend on.</label>
    </div>
    <div>
      <input type="checkbox" id="choiceB" value="choiceB" name="choice">
      <label for="choiceB">Equal to my whole life.</label>
    </div>
    <div>
      <input type="checkbox" id="choiceC" value="choiceC" name="choice" checked>
      <label for="choiceC">It is always with me.</label>
    </div>
    </fieldset>
    <textarea>
     
    </textarea>
     <input type="submit" id="submit" value="submit">
  </form>
  <body></body>
</html>
