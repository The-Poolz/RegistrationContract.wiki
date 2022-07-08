<table>
<thead>
<tr>
<th align="center">functions</th>
<th>events</th>
<th>links</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center"><b>SetFeeToken</b></td>
<td align="left"><pre>
       <b>if token reserve is 0</b>
       NewFeeToken(address NewFeeToken, address OldFeeToken)
<br>
       <b>if token reserve is 0 and FeeToken is not zero</b>
       TransferOut(uint256 Amount, address To, address Token)
       Transfer(address indexed from, address indexed to, uint256 value)
       NewFeeToken(address NewFeeToken, address OldFeeToken)
<br>
       <b>if token reserve is 0 and FeeToken is zero</b>
       Transfer(address indexed from, address indexed to, uint256 value)
       NewFeeToken(address NewFeeToken, address OldFeeToken)</pre>
<td><a href="https://testnet.bscscan.com/tx/0x432e2d652d55e27b6612e368f287fa9c30b5d24632a07ab52f22bf143f0cd746#eventlog">SetFeeToken</a></td>
</tr>
<tr>
<td align="center"><b>SetFeeAmount</b></td>
<td align="left"><pre>
       NewFeeAmount(uint256 NewFeeAmount, uint256 OldFeeAmount)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0xc23988f49603d509593b018ecc3e89a9f33bebdb9454a715905ad4408a058839#eventlog">SetFeeAmount</a></td>
</tr>
<tr>
<td align="center"><b>Pause</b></td>
<td align="left"><pre>
       Paused(address account)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0x2d2ec612ded35c4213e17f72e9bc15c67007b801784dfd5da359446584e81aa4#eventlog">Pause</a></td>
</tr>
<tr>
<td align="center"><b>Unpause</b></td>
<td align="left"><pre>
       Unpaused(address account)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0x1c43994dfeaac26f11051827b99cbab76010d7b0623e82278e7ea36037d5663a#eventlog">Unpause</a></td>
</tr>
<tr>
<td align="center"><b>DeactivatePool</b></td>
<td align="left"><pre>
       RegistrationPoolDeactivated(uint256 PoolId)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0xd06134ea0721086b57f2a6860f1720f39fe5f08c200ddbb4cae56fc56bd99c26">DeactivatePool</a></td>
</tr>
<tr>
<td align="center"><b>ActivatePool</b></td>
<td align="left"><pre>
       RegistrationPoolActivated(uint256 PoolId)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0x06d54e0a57726838da8c34fdda0fbdb13d482c97b37a807ec4bbad9a8fccd09c">ActivatePool</a></td>
</tr>
<tr>
<td align="center"><b>Register</b></td>
<td align="left"><pre>
<b>if don't pay fee and _token is not zero</b>
    <b>if token reserve is 0</b>
       NewFeeToken(address NewFeeToken, address OldFeeToken)
       NewRegistrationPoolCreated(uint256 PoolId, string[] Keys, address Owner, address TokenFee, uint256 Fee)
<br>
    <b>if token reserve is not 0</b>
       TransferOut(uint256 Amount, address To, address Token)
       Transfer(address indexed from, address indexed to, uint256 value)
       NewFeeToken(address NewFeeToken, address OldFeeToken)
       NewRegistrationPoolCreated(uint256 PoolId, string[] Keys, address Owner, address TokenFee, uint256 Fee)
<br>
<b>if don't pay fee and _token is not zero</b>
       TransferOut(uint256 Amount, address To, address Token)
       Transfer(address indexed from, address indexed to, uint256 value)
       NewFeeToken(address NewFeeToken, address OldFeeToken)
       NewRegistrationPoolCreated(uint256 PoolId, string[] Keys, address Owner, address TokenFee, uint256 Fee)
<b>if pay fee with main coin</b>
       TransferIn(uint256 Amount, address From, address Token)
       TransferInETH(uint256 Amount, address From)
       NewRegistrationPoolCreated(uint256 PoolId, string[] Keys, address Owner, address TokenFee, uint256 Fee)
<br>
<b>if pay fee with erc20 </b>
       TransferIn(uint256 Amount, address From, address Token) 
       TransferIn(uint256 Amount, address From, address Token) 
       NewRegistrationPoolCreated(uint256 PoolId, string[] Keys, address Owner, address TokenFee, uint256 Fee)
</pre>
</td>
<td><a href="https://testnet.bscscan.com/tx/0x1423eed0585bd997529a4d7dc18f4274d2402c5e605155b7d4e7a1d72315a257">Register</a></td>
</tr>
<tr>
<td align="center"><b>SetRegisterToken</b></td>
<td align="left"><pre>
       <b>if token reserve is 0</b>
       NewFeeToken(address NewFeeToken, address OldFeeToken)
<br>
       <b>if token reserve is 0 and FeeToken is not zero</b>
       TransferOut(uint256 Amount, address To, address Token)
       Transfer(address indexed from, address indexed to, uint256 value)
       NewFeeToken(address NewFeeToken, address OldFeeToken)
<br>
       <b>if token reserve is 0 and FeeToken is zero</b>
       Transfer(address indexed from, address indexed to, uint256 value)
       NewFeeToken(address NewFeeToken, address OldFeeToken)</pre>
<td><a href="https://testnet.bscscan.com/tx/0x7464042ff63de66e5c5d7dbe28a58cc74c1aacc54e99e0235180c4ab4cd72bc3">SetRegisterToken</a></td>
</tr>
<tr>
<td align="center"><b>SetRegisterPrice</b></td>
<td align="left"><pre>
       NewFeeAmount(_amount, Fee)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0x416873d8a7c17cd7ff6452bcd39d9dcabeddafcadb40412f8c64ee08c63a364c">SetRegisterPrice</a></td>
</tr>
<tr>
<td align="center"><b>EditValues</b></td>
<td align="left"><pre>
       SignUpValuesChanged(string[] NewValues, string[] OldValues)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0xdb57ba6db9e94d4156a8917b88b1a11f7fe48a46753f647fa4163476c606f9f6">EditValues</a></td>
</tr>
<tr>
<td align="center"><b>WithdrawPoolFee</b></td>
<td align="left"><pre>
       Transfer(address indexed from, address indexed to, uint256 value)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0x7c850d75e8e4502b942ded2d65e94f90540372ce0db7fc8f508bcde6e1abf076">WithdrawPoolFee</a></td>
</tr>
<tr>
<td align="center"><b>WithdrawFee</b></td>
<td align="left"><pre>
       </pre></td>
<td><a href="https://testnet.bscscan.com/tx/0x7464042ff63de66e5c5d7dbe28a58cc74c1aacc54e99e0235180c4ab4cd72bc3">WithdrawFee</a></td>
</tr>
</tbody>
</table>