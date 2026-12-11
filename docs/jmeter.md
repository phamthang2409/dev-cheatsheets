# JMeter Performance Testing

- Always run load tests in non-GUI mode: `jmeter -n -t plan.jmx -l results.jtl` 
- Generate HTML report: `jmeter -g results.jtl -o report/` 
- Use CSV Data Set Config for parameterized test accounts

