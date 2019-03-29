USE [DIGIENT]
GO
/****** Object:  StoredProcedure [dbo].[EstadoCuentaEnc_Previa]    Script Date: 05/06/2018 11:10:41 a.m. ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROCEDURE [dbo].[EstadoCuentaDiarioEnc_Previa] 
  @Pv_tipoReporte CHAR(1),
  @Pd_fecha DATETIME,
  @Pn_numeroCuenta INT
AS
/*************************************************************
 DESCRIPCION: Procedimiento para generar los estados de cuenta
 de tarjeta de creditos al dia.

 REVISIONES:
 Ver	Fecha		    Autor			    Descripcion
 ====	==========	============	==========================
 1.0	27/06/2018	mapastora	    Creacion del procedimiento   
*************************************************************/  
BEGIN
  
	DECLARE @AnclaMes numeric(6,0),
		@Ld_fechaCorte DATE,
		@Ld_fechaInicioCorte DATE,
		@Ld_fechaUltimoCierre DATE,
		@Ld_fechaProcesoIni DATE,
		@Ld_fechaProcesoFin DATE,
		@Lv_ano CHAR(2),
		@Lv_mes CHAR(2),
		@Lv_empresa CHAR(2),
		@Lv_cartera CHAR(2),
		@Ln_result INT,
		@Lv_tipoReporte char(1);
  
	SET @AnclaMes = CONVERT(NUMERIC,LEFT(CONVERT(NVARCHAR,@Pd_fecha,112),6));
	SET @Ld_fechaCorte = CONVERT(NVARCHAR,@Pd_fecha,112);
	SET @Ld_fechaInicioCorte  = DATEADD(MONTH, DATEDIFF(MONTH, 0, @Ld_fechaCorte), 0)
	SET @Lv_ano = RIGHT(CONVERT(CHAR(4),YEAR(@Pd_fecha)),2)
	SET @Lv_mes = RIGHT('00' + LTRIM(RTRIM(CONVERT(CHAR(2),MONTH(@Pd_fecha)))),2)
	SET @Lv_empresa = '06'
	SET @Lv_cartera = RIGHT('00' + LTRIM(RTRIM(CONVERT(CHAR(2),DAY(@Pd_fecha)))),2)
	SET @Lv_tipoReporte = @Pv_tipoReporte;

	SELECT
		numusu,
		sum(point_total) puntosTotales
	INTO #mastercard_puntos
	FROM VASA.dbo.mastercard_puntos
	GROUP BY numusu

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaDiarioEnc_Previa'
	,'EstadoCuentaDiarioEnc_Previa'
	,'Inicio de proceso'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	SELECT @Ld_fechaUltimoCierre = CONVERT(NVARCHAR,MAX(FECHA_CIERRE_LIQ_ACT),112) 
	FROM VASA.dbo.PCMCAB01 
	WHERE NUMUSU=@Pn_numeroCuenta 

	IF @Ld_fechaUltimoCierre IS NULL
		BEGIN
			SELECT @Ld_fechaUltimoCierre=CONVERT(NVARCHAR,MIN(FEC_PRESENTACION_VASA),112)
			FROM VASA.dbo.PCRENDIR_D
			WHERE NUMUSU=@Pn_numeroCuenta 
			AND EVENTO=101
			AND COD_OPERACION NOT IN(50005,50090,50091,102792,192792)
		END
		
	IF @Ld_fechaCorte < @Ld_fechaUltimoCierre
		BEGIN					
			RETURN 0
		END

	SELECT @Ld_fechaProcesoIni = CONVERT(NVARCHAR,DATEADD(D,1,@Ld_fechaUltimoCierre),112)

	SELECT @Ld_fechaProcesoFin = CONVERT(NVARCHAR,DATEADD(D,2,@Ld_fechaCorte),112)

	SET LANGUAGE spanish;

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaDiarioEnc_Previa'
	,'EstadoCuentaDiarioEnc_Previa'
	,'Eliminar registros'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	DELETE FROM dbo.EstadoCuentaPrevia_Enc
	WHERE FechaCorte <= @Ld_fechaCorte
	and tipoReporte = @Lv_tipoReporte;

	DELETE FROM dbo.EstadoCuentaPrevia_Det
	WHERE tipoReporte = @Lv_tipoReporte;

	DELETE FROM dbo.EstadoCuentaVista_Enc_fFecha
	WHERE FechaCorte <= @Ld_fechaCorte
	AND tipoReporte = @Lv_tipoReporte;

	DELETE FROM dbo.EstadoCuentaVista_Enc
	WHERE FechaCorte <= @Ld_fechaCorte
	and tipoReporte = @Lv_tipoReporte;

	DELETE FROM dbo.EstadoCuentaVista_Det
	WHERE tipoReporte = @Lv_tipoReporte;


	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaDiarioEnc_Previa'
	,'EstadoCuentaDiarioEnc_Previa'
	,'Inserta en EstadoCuentaPrevia_Enc'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------
   
	INSERT INTO dbo.EstadoCuentaPrevia_Enc (
		AnclaMes
		,FechaCorte
		,IdLiquidacion
		,NumeroCuenta
		,Producto
		,GrupoAfinidad
		,nombreMercadeable
		,NombreTitular
		,Correo
		,cc_Correo
		,NumeroTarjeta
		,Periodo
		,SaldoActualHNL
		,SaldoActualUSD
		,PagoMinimoHNL
		,PagoMinimoUSD
		,PagoAtrasadoHNL
		,PagoAtrasadoUSD
		,FechaMaximaPago
		,FechaMaximaPagoLetras
		,SaldoAntHNL
		,SaldoAntUSD
		,MonedaLimite
		,LimiteCompra
		,LimiteDisponible
		,MontoExtra
		,SaldoExtra
		,DisponibleExtra
		,InteresAdeudadosHNL
		,InteresAdeudadosUSD
		,InteresesDevengadosHNL
		,InteresesDevengadosUSD
		,InteresProyectadosHNL
		,InteresProyectadosUSD
		,TasaInteresHNL
		,TasaInteresUSD
		,DiasMoraHNL
		,DiasMoraUSD
		,CuotasVencidasHNL
		,CuotasVencidasUSD
		,DiasPagoDeuda
		,EstadoElectronico
		,estadoFisico
		,productoDigient
		,puntosGanadosMes
		,puntosTotales
		,ahorroAcumuladoHNL
		,ahorroAcumuladoUSD
		,ahorroAnioActualHNL
		,ahorroAnioActualUSD
		,ahorroAnioPasadoHNL
		,ahorroAnioPasadoUSD
		,ahorroAcumuladoMesHNL
		,ahorroAcumuladoMesUSD
		,numeroDocumento
		,ruta
		,dir1
		,dir2
		,dir3
		,dir4
		,dir5
		,dir6
		,dir7
		,tipoReporte
	)
	SELECT
		@AnclaMes
		,@Ld_fechaCorte
		,A.IdLiquidacion
		,A.NUMUSU
		,A.Producto
		,A.GrupoAfinidad
		,A.nombreMercadeable
		,A.NombreTitular
		,A.Correo
		,A.cc_correo
		,A.NumeroTarjeta
		,A.Periodo
		,A.SaldoActualHNL
		,A.SaldoActualUSD
		,A.PagoMinimoHNL
		,A.PagoMinimoUSD
		,A.PagoAtrasadoHNL
		,A.PagoAtrasadoUSD
		,A.FechaMaximaPago
		,DATENAME(dw,A.FechaMaximaPago)+', ' + RIGHT('00'+DATENAME(dd,A.FechaMaximaPago),2) + ' '+ LEFT(DATENAME(mm,A.FechaMaximaPago),3)+'. '+ DATENAME(yy,A.FechaMaximaPago) FechaMaximaPagoLetras
		,A.SaldoAntHNL
		,A.SaldoAntUSD
		,A.MonedaLimite
		,A.LimiteCompra
		,A.LimiteDisponible
		,A.MontoExtra
		,A.SaldoExtra
		,A.DisponibleExtra
		,A.InteresAdeudadosHNL
		,A.InteresAdeudadosUSD
		,A.InteresesDevengadosHNL
		,A.InteresesDevengadosUSD
		,A.InteresProyectadosHNL
		,A.InteresProyectadosUSD
		,CONVERT(NVARCHAR,A.TasaInteresHNL)+'%'
		,CONVERT(NVARCHAR,A.TasaInteresUSD)+'%'
		,CONVERT(NVARCHAR,A.DiasMoraHNL)+' Días'
		,CONVERT(NVARCHAR,A.DiasMoraUSD)+' Días'
		,CONVERT(NVARCHAR,A.CuotasVencidasHNL) + ' Cuotas'
		,CONVERT(NVARCHAR,A.CuotasVencidasUSD) + ' Cuotas'
		,CASE
			WHEN (A.PagoMinimoHNL > 0) AND (A.SaldoActualHNL > 0) AND (A.TasaInteresHNL > 0 ) AND (A.PagoMinimoHNL > A.MontoCuotasLps) THEN
				'Número de meses que tardaría en cancelar el saldo total, si en lo sucesivo no hay más consumos ni cargos por servicios, y usted cancela solamente el pago mínimo: ' + 
				convert(varchar(5), vasa.dbo.Plazo_Pago_Minimo(60,A.PagoMinimoHNL,A.TasaInteresHNL/100,A.SaldoActualHNL,A.MontoCuotasLps)) + ' Meses'
			WHEN ((A.SaldoActualHNL<=0) OR (A.SaldoActualHNL=A.PagoMinimoHNL)) THEN
				'Número de meses que tardaría en cancelar el saldo total, si en lo sucesivo no hay más consumos ni cargos por servicios, y usted cancela solamente el pago mínimo: 0 Meses'
			WHEN (A.SaldoActualHNL>0 AND A.PagoMinimoHNL=0) THEN
				'Número de meses que tardaría en cancelar el saldo total, si en lo sucesivo no hay más consumos ni cargos por servicios, y usted cancela solamente el pago mínimo: 60 Meses'
			ELSE
				'Número de meses que tardaría en cancelar el saldo total, si en lo sucesivo no hay más consumos ni cargos por servicios, y usted cancela solamente el pago mínimo: 60 Meses'
		END  DiasPagoDeuda
		--,'Número de meses que tardaría en cancelar el saldo total, si en lo sucesivo no hay más consumos ni cargos por servicios, y usted cancela solamente el pago mínimo: 60 Meses' DiasPagoDeuda
		,A.EstadoElectronico
		,A.estadoFisico
		,A.productoDigient
		,A.puntosGanadosMes
		,a.puntosTotales		
		,a.ahorroAcumuladoHNL
		,a.ahorroAcumuladoUSD
		,a.ahorroAnioActualHNL
		,a.ahorroAnioActualUSD
		,a.ahorroAnioPasadoHNL
		,a.ahorroAnioPasadoUSD
		,a.ahorroAcumuladoMesHNL
		,a.ahorroAcumuladoMesUSD
		,a.numeroDocumento
		,a.ruta
		,A.dir1
		,A.dir2
		,A.dir3
		,A.dir4
		,A.dir5
		,A.dir6
		,A.dir7
		,@Lv_tipoReporte
	FROM 
		(SELECT
			ISNULL(A.ID,1) IdLiquidacion
			,B.NUMUSU
			,B.DENOCTA NombreTitular
			,B.PRODUCTO Producto
			,B.AFF_GROUP GrupoAfinidad
			,I.nombreMercadeable
			,ISNULL(H.correo,'') Correo
			,ISNULL(H.cc_correo,'') cc_correo
			,CASE 
				WHEN B.PRODUCTO = 'MP0102' AND B.AFF_GROUP = '0122' THEN
					D.numtar_16
				ELSE
					D.numtar_16_e1 
			END NumeroTarjeta
			,'Período del '+ CONVERT(NVARCHAR,@Ld_fechaProcesoIni,103) + ' al '+ CONVERT(NVARCHAR,@Ld_fechaCorte,103) Periodo
			,ISNULL(A.SALDO_ACT_MLOCAL,0.00) SaldoActualHNL
			,ISNULL(A.SALDO_ACT_USD,0.00) SaldoActualUSD
			,ISNULL(E.PAGO_MIN_FECHA_LIQ_LOC,0.00) PagoMinimoHNL
			,ISNULL(E.PAGO_MIN_FECHA_LIQ_USD,0.00) PagoMinimoUSD
			,ISNULL(E.PAGO_MINIMO_VENCIDO_ML,0.00) PagoAtrasadoHNL
			,ISNULL(E.PAGO_MINIMO_VENCIDO_USD,0.00) PagoAtrasadoUSD
			,A.FECHA_VTO_LIQ_ACT FechaMaximaPago
			,ISNULL(A.SALDO_ACT_MLOCAL,0.00) SaldoAntHNL
			,ISNULL(A.SALDO_ACT_USD,0.00) SaldoAntUSD
			,B.MDA_LIMCOMP MonedaLimite
			,B.LIMCOMP LimiteCompra
			--,CASE WHEN A.MDA_LIMCOMP = 'L' THEN A.LIMCOMP - (A.SALDO_ACT_MLOCAL + (A.SALDO_ACT_USD * A.CAMBIO)) ELSE A.LIMCOMP - (A.SALDO_ACT_USD + (A.SALDO_ACT_MLOCAL / A.CAMBIO)) END LimiteDisponible
			,ISNULL(E.LIM_OTORGADO_RETIROS,0.00) LimiteDisponible
			,EXFIN.Monto MontoExtra
			,EXFIN.Saldo SaldoExtra
			,ISNULL(F.DISPONIBLE_EXTRA,0.00) DisponibleExtra
			,0.00 InteresAdeudadosHNL
			,0.00 InteresAdeudadosUSD
			,0.00 InteresesDevengadosHNL
			,0.00 InteresesDevengadosUSD
			,0.00 InteresProyectadosHNL
			,0.00 InteresProyectadosUSD
			,E.tna_int_financ_cons_mlocal TasaInteresHNL
			,E.TNA_INT_FINANC_CONS_USD TasaInteresUSD
			,ISNULL(G.TRAMO_MORA_ULT_LIQ_MLOCAL ,0) DiasMoraHNL
			,ISNULL(G.TRAMO_MORA_ULT_LIQ_USD ,0) DiasMoraUSD
			,(ISNULL(G.TRAMO_MORA_ULT_LIQ_MLOCAL ,0)/30) CuotasVencidasHNL
			,(ISNULL(G.TRAMO_MORA_ULT_LIQ_USD ,0)/30) CuotasVencidasUSD
			,ISNULL((SELECT SUM(EX.MONTO_CUOTA) FROM VASA..EXTRAFIN EX WITH(NOLOCK) WHERE EXFIN.NUMUSU = EX.NUMUSU  AND A.FECHA_CORTE= EX.FECHA_CORTE and EX.MONEDA_LIQUIDAR = 340),0.00) MontoCuotasLps
			,ISNULL((SELECT SUM(EX.MONTO_CUOTA) FROM VASA..EXTRAFIN EX WITH(NOLOCK) WHERE EXFIN.NUMUSU = EX.NUMUSU  AND A.FECHA_CORTE= EX.FECHA_CORTE and EX.MONEDA_LIQUIDAR = 840),0.00) MontoCuotasUsd
			,'0' EstadoElectronico
			,'S' estadoFisico
			,J.PRODUCTO_DIGIENT productoDigient,
			ISNULL(A.PUNTOS_ACUM_PERIODO,0) puntosGanadosMes,
			ISNULL(K.puntosTotales,ISNULL(A.PUNTOS_DISPONIBLES,0)) puntosTotales,
			ISNULL((SELECT SUM(monto_lps)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND B.fecha_corte <= @Ld_fechaCorte),0.0) ahorroAcumuladoHNL,
			ISNULL((SELECT SUM(monto_usd)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND B.fecha_corte <= @Ld_fechaCorte),0.0) ahorroAcumuladoUSD,
			ISNULL((SELECT SUM(monto_lps)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND YEAR(B.fecha_corte) = YEAR(@Ld_fechaCorte)),0.0) ahorroAnioActualHNL,
			ISNULL((SELECT SUM(monto_usd)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND YEAR(B.fecha_corte) = YEAR(@Ld_fechaCorte)),0.0) ahorroAnioActualUSD,
			ISNULL((SELECT SUM(monto_lps)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND YEAR(B.fecha_corte) = YEAR(@Ld_fechaCorte)-1),0.0) ahorroAnioPasadoHNL,
			ISNULL((SELECT SUM(monto_usd)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND YEAR(B.fecha_corte) = YEAR(@Ld_fechaCorte)-1),0.0) ahorroAnioPasadoUSD,
			ISNULL((SELECT SUM(monto_lps)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND (B.fecha_corte BETWEEN @Ld_fechaInicioCorte AND @Ld_fechaCorte)),0.0) ahorroAcumuladoMesHNL,
			ISNULL((SELECT SUM(monto_usd)*-1 FROM vasa..DESCUENTOS_CORTE B WHERE A.NUMUSU = B.numusu AND (B.fecha_corte BETWEEN @Ld_fechaInicioCorte AND @Ld_fechaCorte)),0.0) ahorroAcumuladoMesUSD,
			'' numeroDocumento,
			'' ruta,
			A.DOMICILIO1_CORR dir1,
			A.DOMICILIO2_CORR dir2,
			A.DOMICILIO3_CORR dir3,
			A.PUERTA_CORR dir4,
			A.BARRIO_COMUNA_CORR dir5,
			A.CIUDAD_LOCALIDAD_CORR dir6,
			A.COD_PROV_REGION_CORR dir7
	FROM (
		SELECT 
			A.NUMUSU,
			ISNULL(SUM(B.IMPORTE_ORIGINAL_MOVIMIENTO),0.00) as Monto,
			ISNULL(SUM(B.IMPORTE_ORIGINAL_MOVIMIENTO-(B.IMPORTE_LIQUIDADO_PLAN-(B.COSTO_FINANCIERO_PLAN-B.COSTO_FINANCIERO))),0.00) as Saldo  
		FROM VASA.dbo.PCM10ABM_A A 
		LEFT JOIN VASA..EXTRAFIN B ON A.NUMUSU = B.NUMUSU AND B.FECHA_CORTE = @Ld_fechaCorte AND B.GROUP_MOVIMIENTO='EXF'
		GROUP BY A.NUMUSU
	) EXFIN
	INNER JOIN VASA..PCM10ABM_A B ON EXFIN.NUMUSU = B.NUMUSU
	LEFT JOIN VASA..PCMCAB01 A ON B.NUMUSU = A.NUMUSU AND A.FECHA_CIERRE_LIQ_ACT = @Ld_fechaUltimoCierre
	INNER JOIN VASA..CTAS_NRO_SEC_PLASTICO C ON B.NUMUSU = C.NUMUSU
	INNER JOIN VASA..pcm03abm_a D ON C.NUMUSU = D.NUMUSU AND C.nro_sec_plastico = D.nro_sec_plastico 	
	INNER JOIN DIGIENT.dbo.CAT_PLANES_PRODUCTOS_DigiEnt J ON B.PRODUCTO = J.PRODUCTO_VASA AND B.AFF_GROUP = J.AFF_GROUP
	LEFT JOIN #mastercard_puntos K ON A.NUMUSU = K.numusu
	LEFT JOIN VASA..PCA0CART_A_DIARIO E ON A.NUMUSU = E.NUMUSU AND E.FECHA_CORTE = @Ld_fechaCorte
	LEFT JOIN VASA..CUENTAS_CALIFICACIONES F ON A.NUMUSU = F.NUMUSU 
	LEFT JOIN historia..cuentas_corte G ON A.NUMUSU = G.NUMUSU AND G.FECHA_ULTIMA_LIQ = @Ld_fechaCorte AND G.MORA_CONSOLIDADA <= 90
	LEFT JOIN DIGIENT..maestro_clientes_EC H ON A.NUMUSU = H.numusu
	LEFT JOIN DIGIENT..PlanesEstadoCuenta I ON B.PRODUCTO = I.idProducto AND B.AFF_GROUP = I.idGrupoAfinidad AND I.estado = 1
	WHERE A.NUMUSU = @Pn_numeroCuenta) A

	IF (SELECT COUNT(*) FROM dbo.EstadoCuentaPrevia_Enc) = 0
	BEGIN
		PRINT 'NO HAY REGISTROS PARA ESTE CICLO'
		RETURN (0)
	END 
    
	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaDiarioEnc_Previa'
	,'EstadoCuentaDiarioEnc_Previa'
	,'Inserta en EstadoCuentaPrevia_Det'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------
    
	INSERT INTO dbo.EstadoCuentaPrevia_Det (
		AnclaMes
		,IdLiquidacion
		,NumeroCuenta
		,MovFecha
		,MovHora
		,CutRelacionado
		,CAT
		,MovGrupo
		,CodigoOperacion
		,MovDescripcion
		,Comprobante
		,MontoHNL
		,MontoUSD
		,idTipo
		,nombreAgrupamiento
		,nombreAgrupamientoMov
		,orden
		,tipoReporte
	) 
	SELECT 
		@AnclaMes,
		A.IdLiquidacion,
		DET.NUMUSU NumeroCuenta,   
		DET.FEC_ORIGEN MovFecha,  
		'' MovHora,
		'' CutRelacionado,
		'' CAT,
		DET.GROUP_MOVIMIENTO MovGrupo,
		CASE
			WHEN RIGHT('000000' + CONVERT(VARCHAR(6),DET.COD_OPERACION),6) = '991152' THEN
				'991052'
			ELSE
				RIGHT('000000' + CONVERT(VARCHAR(6),DET.COD_OPERACION),6)
		END CodigoOperacion,
		CASE
			WHEN DET.GROUP_MOVIMIENTO = 'AJD' AND RIGHT('000000' + CONVERT(VARCHAR(6),DET.COD_OPERACION),6) = '800013' THEN
				RIGHT(DET.NOMBRE_ESTABLECIMIENTO,38) + ' 2015'
			WHEN RIGHT('000000' + CONVERT(VARCHAR(6),DET.COD_OPERACION),6) = '991152' THEN
				'INTERESES FINANCIACION'
			ELSE
				ISNULL(DET.NOMBRE_ESTABLECIMIENTO,'')
		END MovDescripcion,
		DET.NRO_COMPROBANTE Comprobante,
		CASE 
			WHEN DET.MONEDA_LIQUIDAR = '340' THEN 
				DET.IMPTE_LIQUIDAR 
			WHEN DET.MONEDA_LIQUIDAR = '840' THEN 
				0 
		END  MontoHNL,
		CASE 
			WHEN DET.MONEDA_LIQUIDAR = '340' THEN 
				0
			WHEN DET.MONEDA_LIQUIDAR = '840' THEN 
				DET.IMPTE_LIQUIDAR 
		END  MontoUSD,
		OperAgrup.idTipo,
		tipoAgrup.signo+' '+tipoAgrup.nombre nombreAgrupamiento,
		CASE
			WHEN OperAgrup.idTipo = 4 THEN
				CASE
					WHEN A.GrupoAfinidad = '0122' THEN
						tipoAgrup.signo+' PRÉSTAMO NO. '+A.NombreTitular+' '+tipoAgrup.nombre+' '+RIGHT(b.APYNOMTAR,LEN(b.APYNOMTAR)-CHARINDEX ('/',b.APYNOMTAR,1)) + ' ' + LEFT(b.APYNOMTAR,CHARINDEX ('/',b.APYNOMTAR,1)-1)
					WHEN b.APYNOMTAR IS NULL THEN
						tipoAgrup.signo+' '+tipoAgrup.nombre
					ELSE
						tipoAgrup.signo+' TARJETA '+vasa.dbo.TarjetaMask(substring(DET.NUMTAR_19,1,16),'X',6,6)+' '+tipoAgrup.nombre+' '
						+RIGHT(b.APYNOMTAR,LEN(b.APYNOMTAR)-CHARINDEX ('/',b.APYNOMTAR,1)) + ' ' + LEFT(b.APYNOMTAR,CHARINDEX ('/',b.APYNOMTAR,1)-1)
				END
			ELSE
				tipoAgrup.signo+' '+tipoAgrup.nombre 
		END nombreAgrupamientoMov,
		tipoAgrup.orden,
		@Lv_tipoReporte
	FROM VASA.dbo.PCRENDIR_D  DET WITH(NOLOCK)
	INNER JOIN dbo.EstadoCuentaPrevia_Enc A ON DET.NUMUSU = A.NumeroCuenta and A.tipoReporte = 'D'
	LEFT JOIN DIGIENT.dbo.OperacionesAgrupamientoEstadoCuenta OperAgrup ON RIGHT('000000' + CONVERT(VARCHAR(6),DET.COD_OPERACION),6) = OperAgrup.codigoOperacion
	LEFT JOIN DIGIENT.dbo.TiposAgrupamientoEstadoCuenta tipoAgrup ON OperAgrup.idTipo = tipoAgrup.idTipo AND tipoAgrup.estado = 1
	LEFT JOIN VASA.dbo.PCM03ABM_A B WITH(NOLOCK) ON DET.NUMUSU = B.NUMUSU AND vasa.dbo.TarjetaMask(substring(DET.NUMTAR_19,1,16),'X',6,6) = B.NUMTAR_16_E1
	WHERE DET.NUMUSU=@Pn_numeroCuenta 
	AND DET.CUT NOT IN (SELECT CUT FROM VASA.dbo.PCRENDIR_D WHERE EVENTO = 701 AND CUT = det.CUT AND NUMUSU = det.NUMUSU)
	AND (DET.FEC_PRESENTACION_VASA BETWEEN  @Ld_fechaProcesoIni  AND @Ld_fechaProcesoFin)
	AND DET.EVENTO=101 
	AND DET.COD_OPERACION NOT IN(50005,50090,50091,102792,192792)
	AND DET.NUMTAR_19 <> '0'
	AND ISNULL(DET.MONEDA_LIQUIDAR, '') <> ''

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaDiarioEnc_Previa'
	,'EstadoCuentaDiarioEnc_Previa'
	,'Actualizar Saldos'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	DECLARE 
		@Ln_MontoHNL MONEY,
		@Ln_MontoUSD MONEY;

	SELECT
		@Ln_MontoHNL = ISNULL(SUM(MontoHNL),0.00)
		,@Ln_MontoUSD = ISNULL(SUM(MontoUSD),0.00)
	FROM dbo.EstadoCuentaPrevia_Det
	WHERE NumeroCuenta = @Pn_numeroCuenta
	and tipoReporte = @Lv_tipoReporte;

	UPDATE dbo.EstadoCuentaPrevia_Enc
	SET SaldoActualHNL = SaldoAntHNL + @Ln_MontoHNL
		,SaldoActualUSD = SaldoAntUSD + @Ln_MontoUSD

	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaDiarioEnc_Previa'
	,'EstadoCuentaDiarioEnc_Previa'
	,'Agrupar intereses EstadoCuentaPrevia_Det'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------

	select NumeroCuenta, MovGrupo, CodigoOperacion, MovDescripcion, sum(MontoHNL) MontoHNL, sum(MontoUSD) MontoUSD 
	into #intereses_fin_antic
	from dbo.EstadoCuentaPrevia_Det
	where MovGrupo = 'CGO'
	AND CodigoOperacion ='991052'
	group by  NumeroCuenta, MovGrupo, CodigoOperacion, MovDescripcion
	order by NumeroCuenta
	
	--------------------------------------------------------------------------------------------
	
	update dbo.EstadoCuentaPrevia_Det
	set MontoHNL = w.MontoHNL, MontoUSD = w.MontoUSD
	from dbo.EstadoCuentaPrevia_Det v, #intereses_fin_antic w
	where v.NumeroCuenta = w.NumeroCuenta
	and v.MovGrupo = w.MovGrupo
	and v.CodigoOperacion = w.CodigoOperacion ;
	
	------------------------------------------------------------------------------------------
	
	WITH det
	AS (
		SELECT 
			*,
			ROW_NUMBER () 
			OVER(PARTITION BY NumeroCuenta,MovGrupo,CodigoOperacion 
			ORDER BY NumeroCuenta,MovGrupo,CodigoOperacion DESC) AS RowN  
		FROM dbo.EstadoCuentaPrevia_Det 
		WHERE MovGrupo = 'CGO'
		AND CodigoOperacion ='991052'
	)
	UPDATE det
	SET fila = RowN	

	DELETE  dbo.EstadoCuentaPrevia_Det
	WHERE fila > 1
				
	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaDiarioEnc_Previa'
	,'EstadoCuentaDiarioEnc_Previa'
	,'Ejecutar procedimiento EstadoCuentaEnc_Vista'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------
	
	EXEC [dbo].[EstadoCuentaEnc_Vista]  @Ld_fechaCorte, @Ln_result OUTPUT; 

	IF @Ln_result = 1
	BEGIN
		RETURN (0)
	END

	DROP TABLE #mastercard_puntos;
	DROP TABLE #intereses_fin_antic;
	----------------------------------------------------------------
	INSERT INTO vasa..VERIFICA_ETAPA_PROCESOS
	SELECT 
	GETDATE() 
	,'EstadoCuentaDiarioEnc_Previa'
	,'EstadoCuentaDiarioEnc_Previa'
	,'Termino proceso EstadoCuentaEnc_Previa'
	,CONVERT(VARCHAR(50),SERVERPROPERTY('MachineName') )
	,CONVERT(VARCHAR(25),SYSTEM_USER)
	----------------------------------------------------------------   

	SELECT
		FechaCorte, 
		NumeroCuenta, 
		Producto,
		GrupoAfinidad,
		nombreMercadeable,
		NombreTitular, 
		Correo, 
		NumeroTarjeta, 
		Periodo, 
		SaldoActualHNL, 
		SaldoActualUSD, 
		PagoMinimoHNL, 
		PagoMinimoUSD, 
		PagoAtrasadoHNL, 
		PagoAtrasadoUSD, 
		FechaMaximaPagoLetras, 
		SaldoAntHNL, 
		SaldoAntUSD, 
		MonedaLimite, 
		CONVERT(NUMERIC(16,2),ROUND(LimiteCompra,2,1)) AS LimiteCompra, 
		CONVERT(NUMERIC(16,2),ROUND(LimiteDisponible,2,1)) AS LimiteDisponible, 
		CONVERT(NUMERIC(16,2),ROUND(MontoExtra, 2,1)) AS MontoExtra,
		CONVERT(NUMERIC(16,2),ROUND(SaldoExtra, 2,1)) AS SaldoExtra,
		CONVERT(NUMERIC(16,2),ROUND(DisponibleExtra, 2,1)) AS DisponibleExtra,
		CONVERT(NUMERIC(16,2),ROUND(InteresAdeudadosHNL, 2)) AS InteresAdeudadosHNL, 
		CONVERT(NUMERIC(16,2),ROUND(InteresAdeudadosUSD, 2)) AS InteresAdeudadosUSD,
		CONVERT(NUMERIC(16,2),ROUND(InteresesDevengadosHNL, 2)) AS InteresesDevengadosHNL,
		CONVERT(NUMERIC(16,2),ROUND(InteresesDevengadosUSD, 2)) AS InteresesDevengadosUSD,
		CONVERT(NUMERIC(16,2),ROUND(InteresProyectadosHNL, 2)) AS InteresProyectadosHNL, 
		CONVERT(NUMERIC(16,2),ROUND(InteresProyectadosUSD, 2)) AS InteresProyectadosUSD, 
		TasaInteresHNL, 
		TasaInteresUSD, 
		DiasMoraHNL, 
		DiasMoraUSD, 
		CuotasVencidasHNL, 
		CuotasVencidasUSD, 
		DiasPagoDeuda,
		productoDigient,
		puntosGanadosMes,
		puntosTotales,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAcumuladoHNL,2,1)) AS ahorroAcumuladoHNL,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAcumuladoUSD,2,1)) AS ahorroAcumuladoUSD,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAnioActualHNL,2,1)) AS ahorroAnioActualHNL,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAnioActualUSD,2,1)) AS ahorroAnioActualUSD,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAnioPasadoHNL,2,1)) AS ahorroAnioPasadoHNL,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAnioPasadoUSD,2,1)) AS ahorroAnioPasadoUSD,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAcumuladoMesHNL,2,1)) AS ahorroAcumuladoMesHNL,
		CONVERT(NUMERIC(16,2),ROUND(ahorroAcumuladoMesUSD,2,1)) AS ahorroAcumuladoMesUSD
	FROM DIGIENT.dbo.EstadoCuentaVista_Enc
	WHERE AnclaMes = @AnclaMes
	and NumeroCuenta = @Pn_numeroCuenta
	AND FechaCorte = @Ld_fechaCorte
	and tipoReporte = @Lv_tipoReporte
  
END;