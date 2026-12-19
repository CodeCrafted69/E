
<QueryList>
  <Query Id="0" Path="Microsoft-Windows-DriverFrameworks-UserMode/Operational">
    <Select Path="Microsoft-Windows-DriverFrameworks-UserMode/Operational">
      *[System[Provider[@Name='Microsoft-Windows-DriverFrameworks-UserMode'] and EventID=2003]]
      and
      *[UserData[UMDFHostDeviceArrivalBegin[InstanceId[contains(.,'VID_04E8')]]]]
    </Select>
  </Query>
</QueryList>
