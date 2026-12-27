# fixa2.0-test-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Checkout Demo</title>
<style>
  body { font-family: Arial, sans-serif; margin: 0; padding: 20px; background: #f5f5f5; }
  .modal {
    background: white;
    width: 500px; /* BUG 1: Fixed width, mobile 390px par overflow hoga */
    margin: 40px auto;
    padding: 24px;
    border-radius: 12px;
    box-shadow: 0 4px 20px rgba(0,0,0,0.15);
  }
  .row { display: flex; justify-content: space-between; margin: 12px 0; }
  input { padding: 10px; width: 65%; border: 1px solid #ccc; border-radius: 6px; }
  button { padding: 10px 16px; border: 0; border-radius: 6px; cursor: pointer; }
  #applyBtn { background: #111; color: white; }
  .footer { display: flex; justify-content: space-between; margin-top: 24px; }
  #payBtn { background: #16a34a; color: white; font-weight: bold; width: 200px; }
  #payBtn:disabled { background: #9ca3af; cursor: not-allowed; }
</style>
</head>
<body>

<div class="modal">
  <h2>Checkout</h2>
  <div class="row"><span>Wireless Headphones</span><b>₹2,999</b></div>
  <div class="row"><span>Delivery</span><b>₹99</b></div>

  <div class="row">
    <input id="promo" placeholder="Promo code try karo: SAVE10">
    <button id="applyBtn">Apply</button>
  </div>

  <p id="msg"></p>
  <div class="row"><span>Total</span><b id="total">₹3,098</b></div>

  <div class="footer">
    <button onclick="alert('Cancelled')">Cancel</button>
    <button id="payBtn" onclick="alert('Payment Successful!')">Pay Now</button>
  </div>
</div>

<script>
  const payBtn = document.getElementById('payBtn');
  const total = document.getElementById('total');
  const msg = document.getElementById('msg');

  document.getElementById('applyBtn').onclick = () => {
    const code = document.getElementById('promo').value.trim();

    if (code === 'SAVE10') {
      total.textContent = '₹2,788';
      msg.textContent = 'SAVE10 applied! 10% off mil gaya.';
      msg.style.color = 'green';

      // BUG 2: Promo lagte hi Pay Now galti se disable ho jata hai
      payBtn.disabled = true;
    } else {
      msg.textContent = 'Invalid promo code';
      msg.style.color = 'red';
    }
  };
</script>

</body>
</html>
