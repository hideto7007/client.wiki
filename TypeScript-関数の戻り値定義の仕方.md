```ts

interface amountData {
  leftAmount: number,
  totalAmount: number
}


const getPriceManagementLocalStorage = (): amountData => {
  const storedData = localStorage.getItem(localStorageKeyNameResult.value)

  if (storedData) {
    const parsedData: amountData = JSON.parse(storedData)
    leftAmountValue.value = parsedData.leftAmount
    totalAmountValue.value = parsedData.totalAmount
  }

  return { leftAmount: leftAmountValue.value, totalAmount: totalAmountValue.value }
}


```