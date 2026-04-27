# Cyheckout Payment Enhancement - TODO

## Plan Steps:

- [x] 1. Create TODO.md with plan
- [x] 2. Update src/components/Forms/CheckoutForm.js: Add payment details state, conditional fields (UPI ID/QR, Card inputs, hide for COD), transitions classNames, validation on change/submit, success message
- [x] 3. Update src/utils/validation.js: Add validateUpi, validateCardNumber, validateExpiry, validateCvv
- [x] 4. Add payment CSS to src/components/Forms/Forms.css (fade transitions, responsive grid for fields)
- [x] 5. Test: Select methods, validate fields, place order → success
- [x] 6. Mark complete

✅ Checkout payment enhancement complete!

Test:

1. Add items to cart
2. Go to /checkout
3. Fill billing, select UPI/Card/COD
4. Verify fields show/hide smoothly, validation errors, success message on place order

## Detailed Plan:

**CheckoutForm.js:**

- Add state: `paymentDetails: {}, errors: {}, showSuccess: false`
- Conditional render based on `formData.paymentMethod`:
  - UPI: input UPI ID, QR placeholder button/image
  - Card: inputs for number (\***\*-\*\*** format or simple), expiry (MM/YY), CVV
  - COD: nothing
- onChange: paymentDetails update, clear errors
- handleSubmit: validate payment fields, show success message instead of immediate onOrderComplete, delay redirect/ call
- Transition: className={`payment-fields fade-${method}`} with CSS opacity/transitions

**validation.js:**

- validateUpi: /^[a-zA-Z0-9.-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/
- validateCardNumber: length 16 digits or Luhn algo simple
- validateExpiry: MM/YY format, MM 01-12, YY > current
- validateCvv: 3-4 digits

**CSS:**

- .payment-fields { opacity: 1; transition: opacity 0.3s; }
- .payment-fields.hidden { opacity: 0; height: 0; overflow: hidden; }
- Responsive labels/inputs grid
- QR icon: use emoji or simple SVG

**Followup:** No new deps, uses existing createOrder/clearCart. Test with cart items.

OK to proceed?
