# feature-selection-page

.feature-card-container{
  display:flex;
  padding:20px;
  margin:10px;
  text-align:center;
}

h1{
  text-align:center;
}

.feature-card{
  padding:40px;
  margin:20px;
  border:2px solid black;
  cursor: pointer;
  position: relative;
}

.feature-card:hover{
  background-color:green;
  border-color:orange;
}


.feature-card-container{
  display:flex;
  padding:20px;
  margin:10px;
  text-align:center;

}

h1{
  text-align:center;
}

.feature-card{
  padding:40px;
  margin:20px;
  border:2px solid black;
   cursor: pointer;
  position: relative;
}

.feature-card input {
  display: none;
}


.feature-card:hover{
  background-color:green;
  border-color:orange;
}

.checkmark
{
appearance: none;
  width: 20px;
border-width:15px;
border-color: black;
 height: 20px;
  border: 2px solid black;
  display: inline-block;
  margin:  10px 10px;
  position: relative;
}

.checkmark::after {
  content: "✓";
  
  color: white;
  display: none;
}
