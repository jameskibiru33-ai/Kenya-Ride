

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#087443">
<title>KenyaRide</title>
<script <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f3f7f4;color:#17251e;font-family:Arial,sans-serif}
header{background:#087443;color:white;padding:23px;border-radius:0 0 20px 20px}
.brand{font-size:27px;font-weight:bold}
.brand span{color:#b9f5d2}
main{max-width:550px;margin:auto;padding:18px}
.card{background:white;padding:19px;border-radius:15px;margin-bottom:16px;box-shadow:0 3px 14px #00000009}
h2{font-size:19px}
input,select{width:100%;padding:14px;margin:7px 0 13px;border:1px solid #dce5df;border-radius:9px;font-size:15px}
label{font-size:13px;font-weight:bold}
button{background:#087443;color:white;border:0;padding:14px;border-radius:9px;font-weight:bold;width:100%;margin-top:8px;font-size:15px}
.secondary{background:#e8f4ec;color:#087443}
.vehicle{padding:15px;border:2px solid #ddd;border-radius:12px;text-align:center;cursor:pointer}
.vehicle.active{border-color:#087443;background:#edfaf2}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
#message{padding:10px;border-radius:8px;font-size:14px;white-space:pre-wrap}
.hidden{display:none}
small{color:#65746a}
</style>
</head>
<body>
<header>
 <div class="brand">🇰🇪 Kenya<span>Ride</span></div>
 <p>Move Kenya. Pay fairly. Ride safely.</p>
</header>
<main>
 <section class="card" id="auth">
  <h2>Welcome to KenyaRide</h2>
  <div id="signupFields">
   <label>Full name</label>
   <input id="name" placeholder="Your full name">
   <label>Phone number</label>
   <input id="phone" placeholder="07XXXXXXXX">
  </div>
  <label>Email address</label>
  <input id="email" type="email" placeholder="you@example.com">
  <label>Password</label>
  <input id="password" type="password" placeholder="At least 6 characters">
  <button id="signup" onclick="signUp()">CREATE ACCOUNT</button>
  <button class="secondary" onclick="signIn()">LOGIN</button>
  <p><small>Register as a passenger to start. Driver accounts will be added separately.</small></p>
 </section>

 <section class="card hidden" id="booking">
  <h2>Where are you going?</h2>
  <p id="welcome"></p>
  <label>Pickup location</label>
  <input id="pickup" placeholder="e.g. Westlands, Nairobi">
  <label>Destination</label>
  <input id="destination" placeholder="e.g. Nairobi CBD">
  <h3>Choose your ride</h3>
  <div class="grid">
   <div class="vehicle active" id="car" onclick="choose('car')">
    🚘<br><b>Economy Car</b><br><small>KSh 45/km</small>
   </div>
   <div class="vehicle" id="boda" onclick="choose('boda')">
    🏍️<br><b>Boda</b><br><small>KSh 25/km</small>
   </div>
  </div>
  <p><small>Final fare will be calculated using distance, time and demand.</small></p>
  <label>Payment</label>
  <select id="payment">
   <option value="mpesa">M-Pesa</option>
   <option value="cash">Cash</option>
  </select>
  <button onclick="bookRide()">REQUEST RIDE</button>
  <button class="secondary" onclick="logout()">LOG OUT</button>
 </section>
 <div id="message"></div>
</main>

<script>
const SUPABASE_URL='https://garapmwzkqakzxyaohjt.supabase.co';
const SUPABASE_KEY='sb_publishable_ajIEFIkG9kR8hcikeK7YeA_IC-UsnRF';

const db=window.supabase.createClient(SUPABASE_URL,SUPABASE_KEY);
let rideType='car';
let currentUser=null;

function message(text){
 document.getElementById('message').textContent=text;
}
function choose(type){
 rideType=type;
 document.getElementById('car').classList.toggle('active',type==='car');
 document.getElementById('boda').classList.toggle('active',type==='boda');
}

async function createProfile(user){
 const {data,error}=await db.from('profiles')
  .select('id,full_name,role')
  .eq('id',user.id).maybeSingle();
 if(error) throw error;

 if(!data){
  const {error:insertError}=await db.from('profiles').insert({
   id:user.id,
   full_name:user.user_metadata?.full_name || user.email,
   phone:user.user_metadata?.phone || null,
   role:'passenger'
  });
  if(insertError) throw insertError;
  return {full_name:user.user_metadata?.full_name || user.email,role:'passenger'};
 }
 return data;
}

async function showBooking(user){
 try{
  const profile=await createProfile(user);
  if(profile.role!=='passenger'){
   message('This account is not registered as a passenger.');
   return;
  }
  currentUser=user;
  document.getElementById('auth').classList.add('hidden');
  document.getElementById('booking').classList.remove('hidden');
  document.getElementById('welcome').textContent='Hello, '+profile.full_name;
  message('Connected to KenyaRide successfully.');
 }catch(e){
  message('Profile error: '+e.message);
 }
}

async function signUp(){
 const name=document.getElementById('name').value.trim();
 const phone=document.getElementById('phone').value.trim();
 const email=document.getElementById('email').value.trim();
 const password=document.getElementById('password').value;
 if(!name||!email||!phone||password.length<6){
  message('Enter your name, phone, email and a password of at least 6 characters.');
  return;
 }
 message('Creating your account...');
 const {data,error}=await db.auth.signUp({
  email,password,
  options:{data:{full_name:name,phone}}
 });
 if(error){message(error.message);return;}
 if(data.session){
  await showBooking(data.user);
 }else{
  message('Account created. Check your email to confirm registration, then log in.');
 }
}

async function signIn(){
 const email=document.getElementById('email').value.trim();
 const password=document.getElementById('password').value;
 if(!email||!password){message('Enter email and password.');return;}
 message('Logging in...');
 const {data,error}=await db.auth.signInWithPassword({email,password});
 if(error){message(error.message);return;}
 await showBooking(data.user);
}

async function logout(){
 await db.auth.signOut();
 currentUser=null;
 document.getElementById('booking').classList.add('hidden');
 document.getElementById('auth').classList.remove('hidden');
 message('You have logged out.');
}

async function bookRide(){
 if(!currentUser){message('Please log in first.');return;}
 const pickup=document.getElementById('pickup').value.trim();
 const destination=document.getElementById('destination').value.trim();
 if(!pickup||!destination){
  message('Enter your pickup and destination.');
  return;
 }
 message('Sending ride request...');
 const {data,error}=await db.from('rides').insert({
  passenger_id:currentUser.id,
  vehicle_type:rideType,
  pickup_address:pickup,
  destination_address:destination,
  status:'requested'
 }).select().single();

 if(error){message('Ride request error: '+error.message);return;}
 message('Ride request submitted successfully! Reference: '+data.id+
 '\nWe will connect driver matching next.');
}

db.auth.getSession().then(({data})=>{
 if(data.session) showBooking(data.session.user);
});
</script>
</body>
</html>
