O arquivo [f(x) pmvlow.R](https://github.com/arthurssilva07/packass_thermalcomfort/blob/master/f(x)%20pmvlow.R) corresponde ao modelo de conforto térmico de baixa velocidade do ar (igual ou menor do que 0,10 m/s). Este script possui os seguintes argumentos de entrada:

- `CLO`: clothing insulation [clo] ou isolamento térmico das vestimentas;
- `MET`: metabolic rate [met] ou taxa metabólica dos ocupantes;
- `WME`: mechanical work [met] ou trabalho mecânico;
- `TA`: air temperature [°C] ou temperatura do ar interno;
- `TR`: mean radiant temperature [°C] ou temperatura radiante média;
- `VEL`: air speed [m/s] ou velocidade do ar;
- `RH`: relative humidity [%] ou umidade relativa do ar;
- `PA`: partial water vapor pressure [kPa] ou pressão parcial de vapor de água.
- `APA`: atmospheric pressure [kPa] ou pressão atmosférica.

Dentro do ambiente R, esta função assume o nome `pmvlow()` após ser incorporada com a função `source()`. O **Quadro 1** mostra um exemplo de uso da função `pmvlow()` com argumentos inseridos no próprio console do R. Essa função retorna uma lista de dois valores: o primeiro é o `PMV` e o segundo, o `PPD`.

Nota-se que o argumento `PA` possui valor default igual a 0. Quando o valor de `PA` é igual a 0, o cálculo da pressão de vapor de água é realizado em função da umidade relativa `RH` informada. Como é uma consideração do script original de ISO 7730 (2005), esta possibilidade foi mantida. Assim, deve-se sempre inserir o valor 0 no argumento `PA`, tendo em vista que a umidade relativa é a variável mais presente nas pesquisas científicas da área. O argumento `APA` possui valor default igual a 101,325 kPa. Esse valor representa a pressão atmosférica de 1atm, a nível do mar. Um valor diferente de pressão atmosférica posse ser inserido em substituição ao default.

**Quadro 1** - Exemplo de uso da função `pmvlow()`.

```R
> #pmvlow(CLO,MET,WME,TA,TR,VEL,RH,PA=0,APA=101.325)
> pmvlow(0.5, 1.0, 0.0, 25, 25, 0.06, 60)
PMV    PPD
-0.27    7.00
```